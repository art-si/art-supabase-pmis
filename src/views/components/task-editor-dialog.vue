<template>
  <ArtDialog ref="dialogRef" size="md">
    <div class="pmis-task-editor">
      <ArtEntitySummary spaced>
        <template #icon><ArtSvgIcon :icon="config.icon" /></template>
        <small>MANUAL TASK</small><strong>{{ kindLabel }}临时任务</strong
        ><p>临时任务使用统一方案项目和执行标准，保存后进入同一任务闭环。</p>
      </ArtEntitySummary>
      <ArtForm
        ref="formRef"
        v-model="form"
        :items="items"
        :rules="rules"
        :span="12"
        :gutter="20"
        label-position="top"
      >
        <template #equipmentId
          ><PmisEquipmentSelect
            v-model="form.equipmentId"
            v-model:selected-data="selectedEquipment"
            :tenant-id="form.tenantId"
        /></template>
      </ArtForm>
    </div>
  </ArtDialog>
</template>
<script setup lang="ts">
  import { useTemplateRef } from 'vue'
  import { validateArtFormForSubmit } from '@/utils/form/validate-art-form'
  import { normalizeNullableText } from '@/utils/form/normalize'
  import type { FormRules } from 'element-plus'
  import dayjs from 'dayjs'
  import { notifyFriendlyError } from '@/hooks/core/useArtFeedback'
  import { useTenantScopeStore } from '@/store/modules/tenant-scope'
  import ArtDialog from '@/components/core/dialogs/art-dialog/index.vue'
  import type { ArtDialogExpose } from '@/components/core/dialogs/art-dialog/types'
  import ArtForm, { type FormItem } from '@/components/core/forms/art-form/index.vue'
  import ArtSvgIcon from '@/components/core/base/art-svg-icon/index.vue'
  import type { EmployeeIntegrationItem } from '@/api/integration/employees'
  import {
    fetchPmisPlans,
    savePmisTask,
    type PmisPlan,
    type PmisPlanKind,
    type PmisEquipmentOption,
    type PmisTask
  } from '@pmis/api'
  import PmisEquipmentSelect from './equipment-select.vue'
  import { employeeReferenceSelection } from '@/utils/form/employee-reference'
  import { pmisKindConfig } from './business-config'
  export interface TaskEditorOpenData {
    kind: PmisPlanKind
    row?: PmisTask
    copy?: boolean
  }
  interface FormModel {
    id?: string
    tenantId: string
    planId: string
    equipmentId?: string
    plannedDate: string
    responsibleId?: string
    executionSummary: string
  }
  const emit = defineEmits<{ success: [] }>()
  const tenantScopeStore = useTenantScopeStore()
  const dialogRef = ref<ArtDialogExpose<TaskEditorOpenData>>()
  const formRef = useTemplateRef('formRef')
  const kind = ref<PmisPlanKind>('maintenance')
  const plans = shallowRef<PmisPlan[]>([])
  let planLoadController: AbortController | undefined
  onScopeDispose(() => planLoadController?.abort())
  watch(
    () => tenantScopeStore.revision,
    () => {
      planLoadController?.abort()
      void dialogRef.value?.handleClose()
    },
    { flush: 'sync' }
  )
  const selectedEquipment = shallowRef<PmisEquipmentOption[]>([])
  const selectedResponsible = shallowRef<EmployeeIntegrationItem[]>([])
  const initial = (): FormModel => ({
    id: undefined,
    tenantId: '',
    planId: '',
    equipmentId: undefined,
    plannedDate: dayjs().format('YYYY-MM-DD'),
    responsibleId: undefined,
    executionSummary: ''
  })
  const form = ref<FormModel>(initial())
  const config = computed(() => pmisKindConfig(kind.value))
  const kindLabel = computed(() => config.value.label)
  const items = computed<FormItem[]>(() => [
    {
      label: '任务方案',
      key: 'planId',
      type: 'select',
      options: plans.value.map((p) => ({ label: p.planName, value: p.id })),
      props: { filterable: true, placeholder: `选择${kindLabel.value}方案` }
    },
    {
      label: '计划日期',
      key: 'plannedDate',
      type: 'date',
      props: { valueFormat: 'YYYY-MM-DD', clearable: false }
    },
    { label: '执行设备', key: 'equipmentId', type: 'slot', span: 12 },
    {
      label: '负责人',
      key: 'responsibleId',
      type: 'employeeSelect',
      span: 12,
      props: {
        selectedData: selectedResponsible.value,
        'onUpdate:selectedData': (rows: EmployeeIntegrationItem[]) => {
          selectedResponsible.value = rows
        },
        tenantId: form.value.tenantId
      }
    },
    {
      label: '任务说明',
      key: 'executionSummary',
      type: 'input',
      span: 24,
      props: { type: 'textarea', rows: 3, maxlength: 1000, showWordLimit: true, resize: 'none' }
    }
  ])
  const rules: FormRules = {
    planId: [{ required: true, message: '请选择任务方案', trigger: 'change' }],
    plannedDate: [{ required: true, message: '请选择计划日期', trigger: 'change' }],
    equipmentId: [{ required: true, message: '请选择一台执行设备', trigger: 'change' }]
  }
  watch(
    () => form.value.planId,
    (id) => {
      const plan = plans.value.find((p) => p.id === id)
      if (plan && form.value.tenantId !== plan.tenantId) {
        form.value.tenantId = plan.tenantId
        form.value.equipmentId = undefined
        form.value.responsibleId = undefined
        selectedEquipment.value = []
        selectedResponsible.value = []
      }
    }
  )
  const submit = async () => {
    if (!(await validateArtFormForSubmit(formRef.value))) return false
    if (!form.value.equipmentId) return false
    await savePmisTask(
      {
        tenantId: form.value.tenantId,
        planId: form.value.planId,
        equipmentId: form.value.equipmentId,
        plannedDate: form.value.plannedDate,
        responsibleEmployeeId: form.value.responsibleId || null,
        taskSource: 'manual',
        executionSummary: normalizeNullableText(form.value.executionSummary)
      },
      form.value.id
    )
    emit('success')
    return true
  }
  const handleOpen = async (data: TaskEditorOpenData) => {
    planLoadController?.abort()
    const controller = new AbortController()
    planLoadController = controller
    kind.value = data.kind
    plans.value = []
    Object.assign(form.value, initial())
    selectedEquipment.value = []
    selectedResponsible.value = []
    if (data.row) {
      Object.assign(form.value, {
        id: data.copy ? undefined : data.row.id,
        tenantId: data.row.tenantId,
        planId: data.row.plan.id,
        equipmentId: data.row.equipment.id,
        plannedDate: data.row.plannedDate,
        responsibleId: data.row.responsible?.id,
        executionSummary: data.copy
          ? `${data.row.executionSummary || ''}（复制）`
          : data.row.executionSummary || ''
      })
      selectedEquipment.value = [data.row.equipment]
      selectedResponsible.value = employeeReferenceSelection(
        data.row.responsible,
        data.row.tenantId
      )
    }
    await dialogRef.value?.handleOpen(data, {
      title: `${data.copy ? '复制' : data.row ? '编辑' : '新增'}${kindLabel.value}任务`,
      subtitle: data.row?.taskNo || '系统将生成月度三位流水任务号',
      confirmText: '保存任务',
      loading: true,
      loadingText: '正在加载可用计划…',
      onOpen: async (_openData, api) => {
        const isCurrent = () => !controller.signal.aborted && api.visible.value
        await nextTick()
        if (!isCurrent()) return
        formRef.value?.clearValidate()
        try {
          const result = await fetchPmisPlans(
            data.kind,
            { current: 1, size: 500, status: 'enabled' },
            { signal: controller.signal, showErrorMessage: false }
          )
          if (isCurrent()) plans.value = result.data
        } catch (error) {
          if (!isCurrent()) return
          notifyFriendlyError(error, '可用方案加载失败，请重新打开任务重试')
          await api.handleClose()
        } finally {
          if (isCurrent()) api.setLoading(false)
          if (planLoadController === controller) planLoadController = undefined
        }
      },
      onClose: () => controller.abort(),
      onConfirm: submit
    })
  }
  defineExpose({ handleOpen })
</script>
<style scoped lang="scss"></style>
