<template>
  <div class="pmis-plan-workspace art-page-view business-workspace-page art-full-height">
    <BusinessWorkspaceHeader
      :eyebrow="config.eyebrow"
      :title="`${kindLabel}方案`"
      :description="description"
      :icon="config.icon"
      :tags="[
        { label: '设备主档联动', type: 'primary' },
        { label: '任务自动生成', type: 'success' },
        { label: '租户隔离', type: 'info' }
      ]"
      :metrics="metrics"
    >
      <template #actions>
        <BusinessTableWorkspaceActions :table="tableRef" />
      </template>
    </BusinessWorkspaceHeader>

    <ArtTableQuery
      ref="tableRef"
      v-model="searchModel"
      :api-fn="fetchData"
      :columns-factory="columnsFactory"
      :search-items="searchItems"
      :header-actions="headerActions"
      :import-context-key="importContextVersion"
      header-actions-placement="workspace"
      :excel-columns="excelColumns"
      :search-bar-props="{ span: 8, labelWidth: 72, showExpand: false, isExpand: true }"
      :table-props="{
        rowKey: 'id',
        tableLayout: 'fixed',
        emptyText: `暂无${kindLabel}方案`,
        emptyDescription: hasAuth(permissions.add)
          ? `点击新增${kindLabel}方案，配置适用设备、执行频次和项目。`
          : ''
      }"
      focusable
      show-focus-mode
    />

    <PmisPlanDialog ref="dialogRef" :workspace-kind="props.kind" @success="refresh" />
    <ArtDrawer ref="drawerRef" :title="`${kindLabel}方案详情`" size="lg">
      <PmisDetailDrawerSections v-if="detailRow">
        <ArtSectionCard title="方案摘要" subtitle="执行节奏与责任范围">
          <ArtDescriptions :columns="2" :data="detailRow" :items="detailDescriptions" />
        </ArtSectionCard>
        <ArtSectionCard
          :title="itemNoun"
          :subtitle="`共 ${detailRow.items.length} 项，按现场执行顺序展示`"
          :empty="detailRow.items.length === 0"
          :empty-description="`该方案尚未配置${itemNoun}。`"
        >
          <ol class="pmis-plan-workspace__item-list">
            <li v-for="item in detailRow.items" :key="item.id || item.sort">
              <span>{{ String(item.sort / 10).padStart(2, '0') }}</span>
              <div
                ><strong>{{ item.itemName }}</strong
                ><small>{{ item.requirement }}</small></div
              >
              <ElTag v-if="item.requirePhoto" size="small" type="warning" effect="plain"
                >需图片</ElTag
              >
            </li>
          </ol>
        </ArtSectionCard>
      </PmisDetailDrawerSections>
    </ArtDrawer>
    <MasterDataDeleteGuard ref="deleteGuardRef" />
  </div>
</template>

<script setup lang="tsx">
  import MasterDataDeleteGuard from '@/components/business/master-data-delete-guard/index.vue'
  import { useRecordDeleteGuard } from '@/hooks/core/useRecordDeleteGuard'

  import { createDateTimeFormatter } from '@/utils/ui/format'
  import { compact, uniq } from 'lodash-es'
  import { ElMessage } from 'element-plus'
  import { getFriendlySupabaseErrorMessage, markErrorAsUserNotified } from '@/utils/supabase'
  import { notifyFriendlyError } from '@/hooks/core/useArtFeedback'
  import { useTenantOperationGuard } from '@/hooks/core/useTenantOperationGuard'
  import { resolveTenantWriteTargetId } from '@/utils/tenant-scope-context'

  import BusinessTableRowActions from '@/components/business/business-table-row-actions/index.vue'
  import ArtButtonMore, {
    type ButtonMoreItem
  } from '@/components/core/forms/art-button-more/index.vue'
  import ArtButtonTable from '@/components/core/forms/art-button-table/index.vue'
  import ArtDescriptions from '@/components/core/base/art-descriptions/index.vue'
  import ArtDrawer from '@/components/core/drawers/art-drawer/index.vue'
  import type { ArtDrawerExpose } from '@/components/core/drawers/art-drawer/types'
  import ArtSectionCard from '@/components/core/surfaces/art-section-card/index.vue'
  import BusinessWorkspaceHeader, {
    type BusinessWorkspaceMetric
  } from '@/components/business/business-workspace-header/index.vue'
  import BusinessTableWorkspaceActions from '@/components/business/business-table-workspace-actions/index.vue'
  import type { SearchFormItem } from '@/components/core/forms/art-search-bar/index.vue'
  import type {
    ArtTableQueryExcelColumn,
    ArtTableQueryExpose,
    ArtTableQueryHeaderAction,
    ArtTableQueryHeaderActionContext
  } from '@/components/core/tables/art-table-query/index.vue'
  import type { ApiRequestOptions } from '@/types/api/request'
  import type { ColumnOption } from '@/types'
  import { useAuth } from '@/hooks/core/useAuth'
  import { useTenantScopeStore } from '@/store/modules/tenant-scope'
  import { useUserStore } from '@/store/modules/user'
  import {
    deletePmisPlans,
    fetchPmisPlans,
    savePmisPlan,
    type PmisPlan,
    type PmisPlanFrequency,
    type PmisPlanInput,
    type PmisPlanKind
  } from '@pmis/api'
  import PmisPlanDialog, { type PmisPlanDialogOpenData } from './plan-dialog.vue'
  import { pmisKindConfig } from './business-config'
  import { pmisPlanPermissions } from './business-permissions'
  import PmisDetailDrawerSections from './detail-drawer-sections.vue'
  const { deleteGuardRef, deleteRecords } = useRecordDeleteGuard('pmis_plan', '保养方案')

  const formatTableDateTime = createDateTimeFormatter({
    format: 'YYYY-MM-DD HH:mm',
    emptyText: '--',
    invalidText: '--'
  })

  const props = defineProps<{ kind: PmisPlanKind }>()
  interface DialogExpose {
    handleOpen: (data: PmisPlanDialogOpenData) => Promise<void>
  }

  const { hasAuth } = useAuth()
  const captureOperation = useTenantOperationGuard()
  const tenantScopeStore = useTenantScopeStore()
  const { effectiveTenantId, tenantOptions } = storeToRefs(tenantScopeStore)
  const userStore = useUserStore()
  const { getDictMap } = storeToRefs(userStore)
  const tableRef = ref<ArtTableQueryExpose>()
  const searchModel = ref<Record<string, unknown>>({ keyword: '', status: '' })
  const dialogRef = ref<DialogExpose>()
  const drawerRef = ref<ArtDrawerExpose<PmisPlan>>()
  const detailRow = shallowRef<PmisPlan>()
  const total = computed(() => tableRef.value?.dataState.pagination.value?.total ?? 0)
  const rows = computed(() => (tableRef.value?.dataState.rows.value ?? []) as readonly PmisPlan[])
  const metricsReady = computed(
    () =>
      tableRef.value?.dataState &&
      !tableRef.value.dataState.loading.value &&
      !tableRef.value.dataState.error.value
  )
  const config = computed(() => pmisKindConfig(props.kind))
  const kindLabel = computed(() => config.value.label)
  const itemNoun = computed(() =>
    ['maintenance', 'preventive'].includes(props.kind) ? '作业项目' : '检查项目'
  )
  const permissions = computed(() => pmisPlanPermissions[props.kind])
  const route = useRoute()
  const importContextVersion = ref(0)
  watch(
    () => [
      route.fullPath,
      props.kind,
      tenantScopeStore.revision,
      effectiveTenantId.value,
      userStore.getUserInfo.userId,
      userStore.getUserInfo.tenantId,
      userStore.isPlatformSuper,
      hasAuth(permissions.value.import)
    ],
    () => {
      importContextVersion.value += 1
    },
    { flush: 'sync' }
  )
  onDeactivated(() => {
    importContextVersion.value += 1
  })
  const description = computed(() => config.value.description)
  const enabledCount = computed(() => rows.value.filter((row) => row.status === 'enabled').length)
  const boundEquipmentCount = computed(() => {
    const bindings = rows.value.flatMap((row) => row.equipmentBindings)
    const ids = compact(bindings.map((item) => item.equipment?.id))
    return ids.length === bindings.length ? uniq(ids).length : '—'
  })
  const itemCount = computed(() => rows.value.reduce((sum, row) => sum + row.items.length, 0))
  const metrics = computed<BusinessWorkspaceMetric[]>(() => [
    {
      label: '方案总数',
      value: metricsReady.value ? total.value : '—',
      description: '当前可见范围',
      icon: 'ri:file-list-3-line'
    },
    {
      label: '启用方案',
      value: metricsReady.value ? enabledCount.value : '—',
      description: '正在生成任务',
      icon: 'ri:checkbox-circle-line',
      tone: 'success'
    },
    {
      label: '覆盖设备',
      value: metricsReady.value ? boundEquipmentCount.value : '—',
      description: '去重设备数量',
      icon: 'ri:tools-line',
      tone: 'primary'
    },
    {
      label: itemNoun.value,
      value: metricsReady.value ? itemCount.value : '—',
      description: '当前页项目总数',
      icon: 'ri:list-check-3',
      tone: 'info'
    }
  ])
  const searchItems = computed<SearchFormItem[]>(() => [
    {
      label: '方案名称',
      key: 'keyword',
      type: 'input',
      props: { clearable: true, placeholder: `搜索${kindLabel.value}方案名称` }
    },
    {
      label: '方案状态',
      key: 'status',
      type: 'select',
      props: { clearable: true, options: getDictMap.value.commonEnabledStatus ?? [] }
    }
  ])
  void userStore.ensureDictLoaded('commonEnabledStatus')
  const fetchData = (params: Record<string, unknown>, options?: ApiRequestOptions) =>
    fetchPmisPlans(
      props.kind,
      {
        current: Number(params.current || 1),
        size: Number(params.size || 20),
        keyword: String(params.keyword || ''),
        status: String(params.status || '') || undefined
      },
      { ...options, showErrorMessage: false }
    )
  watch(
    () => tenantScopeStore.revision,
    () => {
      void tableRef.value?.refreshContext()
    }
  )
  const dialogData = (row?: PmisPlan, copy = false): PmisPlanDialogOpenData => {
    const targetTenantId = resolveTenantWriteTargetId({
      explicitTenantId: row?.tenantId,
      effectiveTenantId: effectiveTenantId.value,
      actorTenantId: userStore.getUserInfo.tenantId,
      canWriteToOtherTenant: userStore.isPlatformSuper
    })
    const availableTenants =
      row || effectiveTenantId.value
        ? tenantOptions.value.filter((item) => item.id === targetTenantId)
        : tenantOptions.value
    return {
      kind: props.kind,
      row,
      copy,
      targetTenantId,
      tenantOptions: availableTenants.map((item) => ({
        label: item.tenantName || item.tenantCode,
        value: item.id
      }))
    }
  }
  const openDialog = async (row?: PmisPlan, copy = false): Promise<void> => {
    const isCurrent = captureOperation()
    const contextVersion = importContextVersion.value
    const permission = copy
      ? permissions.value.copy
      : row
        ? permissions.value.edit
        : permissions.value.add
    try {
      await dialogRef.value?.handleOpen(dialogData(row, copy))
    } catch (error) {
      if (isCurrent() && importContextVersion.value === contextVersion && hasAuth(permission))
        notifyFriendlyError(error, '无法打开方案，请刷新后重试')
    }
  }
  const refresh = (): void => void tableRef.value?.refreshData()
  const showDetail = async (row: PmisPlan): Promise<void> => {
    detailRow.value = row
    await nextTick()
    await drawerRef.value?.handleOpen(row, {
      showFooter: false,
      contentHeight: 'calc(100vh - 90px)'
    })
  }
  const removeRows = async (selected: PmisPlan[]): Promise<void> => {
    await deleteRecords({
      resources: selected.map((row) => ({
        id: String(row.id ?? ''),
        label: String(row.planName ?? '保养方案')
      })),
      permission: permissions.value.delete,
      confirmMessage: `确定删除选中的 ${selected.length} 个${kindLabel.value}方案吗？仍绑定设备的方案不能删除。`,
      remove: async () => {
        await deletePmisPlans(
          selected.map((row) => row.id),
          props.kind
        )
      },
      onDeleted: async () => {
        refresh()
      }
    })
  }
  const frequencyMap: Record<string, PmisPlanFrequency> = {
    daily: 'daily',
    weekly: 'weekly',
    tenday: 'tenday',
    monthly: 'monthly',
    quarterly: 'quarterly',
    yearly: 'yearly',
    每日: 'daily',
    每周: 'weekly',
    每旬: 'tenday',
    每月: 'monthly',
    每季度: 'quarterly',
    每年: 'yearly'
  }
  const importRows = async (importedRows: Record<string, unknown>[]): Promise<void> => {
    const operationCurrent = captureOperation()
    const importKind = props.kind
    const importKindVersion = importContextVersion.value
    const permission = pmisPlanPermissions[importKind].import
    const actorTenantId = userStore.getUserInfo.tenantId
    const scopeTenantId = effectiveTenantId.value
    const canWriteToOtherTenant = userStore.isPlatformSuper
    const availableTenants = tenantOptions.value.map((item) => ({ ...item }))
    const isCurrentContext = () =>
      operationCurrent() &&
      props.kind === importKind &&
      importContextVersion.value === importKindVersion &&
      userStore.getUserInfo.tenantId === actorTenantId &&
      userStore.isPlatformSuper === canWriteToOtherTenant
    const isCurrent = () => isCurrentContext() && hasAuth(permission)
    if (!isCurrentContext()) return
    if (!hasAuth(permission)) throw new Error('当前账号无权导入该方案，请刷新权限后重试')
    let submittedCount = 0
    try {
      const inputs: PmisPlanInput[] = []
      for (const [index, row] of importedRows.entries()) {
        if (!isCurrent()) return
        const tenantSource = String(row['目标租户'] || row['租户'] || '').trim()
        const matchedTenant = availableTenants.find(
          (item) =>
            item.id === tenantSource ||
            item.tenantCode === tenantSource ||
            item.tenantName === tenantSource
        )
        const explicitTenantId = tenantSource
          ? matchedTenant?.id || (tenantSource === actorTenantId ? actorTenantId : undefined)
          : undefined
        if (tenantSource && !explicitTenantId)
          throw new Error(`第 ${index + 2} 行目标租户无效或不在可选范围内`)
        let targetTenantId: string
        try {
          targetTenantId = resolveTenantWriteTargetId({
            explicitTenantId,
            effectiveTenantId: scopeTenantId,
            actorTenantId,
            canWriteToOtherTenant
          })
        } catch (error) {
          throw new Error(
            `第 ${index + 2} 行：${getFriendlySupabaseErrorMessage(error, '目标租户无效')}`,
            { cause: error }
          )
        }
        const planName = String(row['方案名称'] || '').trim()
        const itemName = String(
          row['检查内容'] || row['点检内容'] || row['巡检内容'] || '基础检查'
        ).trim()
        const requirement = String(
          row['检查要求'] || row['检查标准'] || '按设备标准完成检查'
        ).trim()
        const frequencySource = String(row['频次'] || row['执行频次'] || 'daily').trim()
        const frequency = Object.hasOwn(frequencyMap, frequencySource)
          ? frequencyMap[frequencySource]
          : undefined
        if (!planName) throw new Error(`第 ${index + 2} 行缺少方案名称`)
        if (!frequency) throw new Error(`第 ${index + 2} 行执行频次无效`)
        const durationSource = row['完成时长（天）']
        const requiredDays =
          durationSource === null ||
          durationSource === undefined ||
          String(durationSource).trim() === ''
            ? 1
            : Number(durationSource)
        if (!Number.isInteger(requiredDays) || requiredDays < 1 || requiredDays > 365)
          throw new Error(`第 ${index + 2} 行完成时长必须是 1—365 的整数天`)

        inputs.push({
          tenantId: targetTenantId,
          planKind: importKind,
          planName,
          frequency,
          frequencyValue: null,
          advanceDays: 0,
          requiredDays,
          holidayPolicy: 'postpone',
          notificationRules: [],
          requirePhoto: false,
          sopFiles: [],
          status: 'disabled',
          remark: String(row['方案说明'] || 'Excel 导入；请绑定设备和负责人后启用'),
          items: [
            {
              itemName,
              requirement,
              judgmentRule: String(row['判定规则'] || ''),
              requirePhoto: false,
              sort: 10
            }
          ],
          equipmentIds: [],
          responsibleEmployeeIds: []
        })
      }
      for (const input of inputs) {
        if (!isCurrent()) return
        await savePmisPlan(input, undefined, {
          showMessage: false,
          showErrorMessage: false
        })
        submittedCount += 1
        if (!isCurrent()) return
      }
    } catch (error) {
      if (isCurrent()) {
        if (submittedCount) {
          const partialError = new Error(
            `已导入 ${submittedCount} 条方案，其余未完成；请刷新核对结果后重试`,
            { cause: error }
          )
          ElMessage.error(partialError.message)
          throw markErrorAsUserNotified(partialError)
        }
        throw error
      }
      return
    }
    if (!isCurrent() || !importedRows.length) return
    ElMessage.success('方案导入完成')
    refresh()
  }
  const moreActions = (): ButtonMoreItem[] => [
    { key: 'copy', label: '复制方案', icon: 'ri:file-copy-line', auth: permissions.value.copy },
    {
      key: 'delete',
      label: '删除',
      icon: 'ri:delete-bin-6-line',
      color: 'var(--el-color-danger)',
      auth: permissions.value.delete
    }
  ]
  const columnsFactory = (): ColumnOption<PmisPlan>[] => [
    { type: 'selection', width: 48 },
    { type: 'globalIndex', label: '序号', width: 70, fixed: 'left' },
    {
      prop: 'planName',
      label: '方案名称',
      minWidth: 220,
      fixed: 'left',
      formatter: (row) =>
        hasAuth(permissions.value.view) ? (
          <button
            type="button"
            class="pmis-plan-workspace__link"
            onClick={() => void showDetail(row)}
          >
            <strong>{row.planName}</strong>
            <small>设备{pmisKindConfig(row.planKind).label}</small>
          </button>
        ) : (
          <span class="pmis-plan-workspace__link is-static">
            <strong>{row.planName}</strong>
            <small>设备{pmisKindConfig(row.planKind).label}</small>
          </span>
        )
    },
    {
      prop: 'frequency',
      label: '频次',
      width: 100,
      align: 'center',
      dict: { code: 'pmisPlanFrequency', display: 'tag' }
    },
    {
      prop: 'responsibleBindings',
      label: '负责人',
      minWidth: 150,
      formatter: (row) =>
        row.responsibleBindings
          .map((item) => item.employee?.employeeName)
          .filter(Boolean)
          .join('、') || '—'
    },
    {
      prop: 'equipmentBindings',
      label: '适用设备',
      width: 110,
      align: 'center',
      formatter: (row) => `${row.equipmentBindings.length} 台`
    },
    {
      prop: 'items',
      label: itemNoun.value,
      width: 100,
      align: 'center',
      formatter: (row) => `${row.items.length} 项`
    },
    {
      prop: 'requiredDays',
      label: '完成时长',
      width: 110,
      align: 'center',
      formatter: (row) => `${row.requiredDays} 天`
    },
    {
      prop: 'status',
      label: '状态',
      width: 96,
      align: 'center',
      dict: { code: 'commonEnabledStatus', display: 'tag' }
    },
    {
      prop: 'updateTime',
      label: '最近维护',
      width: 164,
      formatter: (row) => formatTableDateTime(row.updateTime)
    },
    {
      prop: 'operation',
      label: '操作',
      width: 176,
      fixed: 'right',
      formatter: (row) => (
        <BusinessTableRowActions>
          <ArtButtonTable
            permission={permissions.value.view}
            type="view"
            onClick={() => void showDetail(row)}
          />
          <ArtButtonTable
            permission={permissions.value.edit}
            type="edit"
            onClick={() => openDialog(row)}
          />
          <ArtButtonMore
            list={moreActions()}
            onClick={(item) =>
              item.key === 'copy' ? openDialog(row, true) : void removeRows([row])
            }
          />
        </BusinessTableRowActions>
      )
    }
  ]
  const headerActions = computed<ArtTableQueryHeaderAction[]>(() => [
    {
      type: 'add',
      label: `新增${kindLabel.value}方案`,
      permission: permissions.value.add,
      onClick: () => openDialog()
    },
    {
      type: 'import',
      permission: permissions.value.import,
      onImportSuccess: importRows
    },
    {
      type: 'export',
      permission: permissions.value.export,
      exportFilename: `${kindLabel.value}方案`
    },
    {
      type: 'delete',
      confirm: false,
      permission: permissions.value.delete,
      selectionRequired: true,
      content: ({ selectedCount }: ArtTableQueryHeaderActionContext) =>
        `确定删除选中的 ${selectedCount} 个方案吗？`,
      onClick: async ({ selectedRows }) => removeRows(selectedRows as PmisPlan[])
    }
  ])
  const excelColumns: ArtTableQueryExcelColumn[] = [
    { key: 'planName', title: '方案名称' },
    { key: 'frequency', title: '频次' },
    { key: 'requiredDays', title: '完成时长（天）' },
    { key: 'status', title: '状态' },
    { key: 'updateTime', title: '最近维护时间' }
  ]
  const detailDescriptions = computed(() =>
    detailRow.value
      ? [
          { key: 'name', label: '方案名称', value: detailRow.value.planName },
          {
            key: 'frequency',
            label: '执行频次',
            value: detailRow.value.frequency,
            dictCode: 'pmisPlanFrequency'
          },
          {
            key: 'equipment',
            label: '适用设备',
            value:
              detailRow.value.equipmentBindings
                .map((item) => item.equipment?.equipmentName)
                .filter(Boolean)
                .join('、') || '—'
          },
          {
            key: 'responsible',
            label: '负责人',
            value:
              detailRow.value.responsibleBindings
                .map((item) => item.employee?.employeeName)
                .filter(Boolean)
                .join('、') || '—'
          },
          {
            key: 'requiredDays',
            label: '要求完成时长',
            value: `${detailRow.value.requiredDays} 天`
          },
          { key: 'remark', label: '方案说明', value: detailRow.value.remark || '—', span: 2 }
        ]
      : []
  )
</script>

<style scoped lang="scss">
  .pmis-plan-workspace {
    :deep(.pmis-plan-workspace__link) {
      display: grid;
      gap: 3px;
      width: 100%;
      padding: 0;
      font: inherit;
      text-align: left;
      cursor: pointer;
      background: transparent;
      border: 0;

      strong {
        color: var(--theme-color);
        text-decoration: underline;
        text-decoration-color: color-mix(in srgb, var(--theme-color) 45%, transparent);
        text-underline-offset: 3px;
      }

      small {
        font-size: 11px;
        color: var(--el-text-color-secondary);
      }

      &:focus-visible {
        outline: 2px solid color-mix(in srgb, var(--theme-color) 55%, transparent);
        outline-offset: 3px;
      }

      &.is-static {
        color: var(--el-text-color-primary);
        cursor: default;
      }
    }

    &__item-list {
      display: grid;
      gap: 0;
      padding: 0;
      margin: 0;
      list-style: none;

      li {
        display: grid;
        grid-template-columns: 34px minmax(0, 1fr) auto;
        gap: 12px;
        align-items: center;
        padding: 12px 0;
      }

      li + li {
        border-top: 1px solid var(--el-border-color-lighter);
      }

      li > span {
        font-variant-numeric: tabular-nums;
        color: var(--theme-color);
      }

      strong,
      small {
        display: block;
      }

      small {
        margin-top: 3px;
        color: var(--el-text-color-secondary);
      }
    }
  }
</style>
