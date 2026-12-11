# 编辑页模板

> [\_shared.md](../_shared.md) · [\_common.md](_common.md)（文件头 / i18n / dictCB / frontendOnly 片段）

生成 `module/<Base>Edit.vue`（layout=module）或 `<Base>Edit.vue`（flat）。

**变体结构**：§3 是完整基座（Variant A）；Variant B / C / D 均为「基座 + 增量」——按增量表在基座上打补丁，禁止整段复制另写。

---

## 1. frontendOnly

禁止 `@/api` import；保存方法体替换为 [\_common.md §4.2](_common.md#42-编辑页保存edit) 的 `emit('saved', ...)` 版本（基座其余不变）。

---

## 2. Footer 按钮配置

配置中的 `## 按钮` 小节定义 Drawer/Dialog footer 的操作按钮。视觉稿格式写作 `### 按钮`（`## 编辑表单` 下子节），顿号 / 逗号分隔，语义相同。

### 配置格式

```markdown
## 按钮
保存,取消

# 或自定义按钮：
## 按钮
保存,取消,发布
```

### 按钮生成规则

| 配置按钮 | 生成内容 |
| -------- | -------- |
| `保存` | `<GvButton type="primary" confirm="false" @click="save<Feature>">保存</GvButton>` |
| `取消` | `<GvButton @click="isShow = false">取消</GvButton>` |
| 自定义（如 `发布`） | `<GvButton type="primary" confirm="false" @click="publish<Feature>">发布</GvButton>` |

### 生成逻辑

- `## 按钮` 省略时，默认生成 `保存`
- 多个按钮用逗号分隔，按声明顺序从左到右排列
- `取消` 按钮：仅生成 `isShow = false` 逻辑，**不**生成对应方法
- 自定义按钮：需在 `@methods` 区生成对应 `<verb><Feature>` 方法（**动词在前** PascalCase，如 `publish<Feature>`）
- 所有按钮放在 `<template #footer>` 内

### 示例

配置：
```markdown
## 按钮
保存,取消,发布
```

生成 template：
```vue
<template #footer>
  <GvButton type="primary" confirm="false" @click="save<Feature>">保存</GvButton>
  <GvButton @click="isShow = false">取消</GvButton>
  <GvButton type="primary" confirm="false" @click="publish<Feature>">发布</GvButton>
</template>
```

---

## 2.1 只读描述子区（GvDescriptions）

视觉稿格式下，`## 编辑表单` 中标注 `（GvDescriptions）` 的子区渲染为**只读**描述块（不进展单校验 / 提交），与 `（GvForm）` 子区并存于同一 Drawer：

```vue
<script lang="tsx" setup>
// helper.tsx 生成：export const build<Feature><Section>InfoHeadList = (): DescItemHead[] => [...]
import { build<Feature>LoginInfoHeadList } from './helper';

// @data
const <feature>LoginInfoHeadList = build<Feature>LoginInfoHeadList();
</script>

<template>
  <!-- 分区标题 = 子标题去注解文本 -->
  <GvDescriptions :item-head="<feature>LoginInfoHeadList" :item-data="props.rowData" />
  <!-- GvForm 子区照旧 -->
</template>
```

- 表结构 `名称|字段|占用列|类型|扩展`，映射规则同 [info.md](info.md)（`span` / `dicType`）
- props（`item-head` / `item-data`）以 MCP `get_props` GvDescriptions 为准
- 编辑 / 新增均展示（数据来自 `rowData`，新增时为空对象）

---

## 2.2 弹窗子表单（`扩展=suffixBtn=…`）

字段 `扩展=suffixBtn=<图标名>:<子表单>(<容器>)`（`类型=text`）的生成：

| 部分 | 生成 |
| ---- | ---- |
| 图标 | helper FormItem 追加 `suffixIcon: '<图标名>'`（GvInput prop，属性查 MCP `get_props` GvInput） |
| 点击行为 | `<Feature>EditActions` 追加 `open<Section>: () => void`（`<Section>` = 子表单标题 PascalCase）；helper FormItem 同时生成 `suffixIconCB: () => actions.open<Section>()`（GvForm 透传给 GvInput，禁止写成 GvForm 的 suffix 事件） |
| 子表单 | 目标 `## 编辑表单 - <子表单>（GvDialog/GvDrawer…）` 小节生成独立 Edit 子组件 `<Base><Section>Edit.vue`（容器 / 宽度取小节注解） |

> 工具栏按钮 / 操作列按钮的「打开抽屉/弹窗」（`targetForm`）除编辑表单画布外，也可指向 `## 选择弹窗 - <名>` 小节——复用 §2.3 的 `Pick<Name>.vue` 组件打开该弹窗（按钮场景无 pickMap / pickTable 回填，仅作打开查看）。

父组件持有子表单弹窗开关并挂载子组件：

```vue
<script setup lang="tsx">
// @data
const <section>EditVisible = ref(false);

// @methods
/**
 * @todo: 打开<子表单标题>
 */
const open<Section> = () => {
  <section>EditVisible.value = true;
};
</script>

<template>
  <div>
    <!-- 主 GvDrawer / GvForm 照旧 -->
    <<Base><Section>Edit v-model:visible="<section>EditVisible" />
  </div>
</template>
```

- 子组件复用 §3 基座模板（frontendOnly 时同 §1），容器为 GvDialog 时 `size` 取注解宽度
- 子表单 `## 按钮` 独立配置（省略默认 `保存`）；`saved` 事件由父组件按需回填触发字段

---

## 2.3 弹出选择（`扩展=pick=…`）

字段 `类型=selectDialog` + `扩展` 关键字 `pick=` / `pickMap=` / `pickTable=`（语法登记见 [config-parser.md §1.7](../config-parser.md)）：

| 部分 | 生成 |
| ---- | ---- |
| 目标小节 | `## 选择弹窗 - <名>（GvDialog[，宽度 N]）`（内含 `### 查询` + `### 表格`）生成独立子组件 `Pick<Name>.vue`：`<GvDialog>`（`size` 取 `pick=` 括号宽度或小节注解）内查询条件 `GvForm`（工厂命名 `create<Feature>Pick<Name>SearchList`，规则同 [search-conditions.md §7](../search-conditions.md)）+ `GvTable`（列转换同 helper.md §9，命名 `create<Feature>Pick<Name>HeadList`）；列表数据接入该弹窗表格自己的「列表数据表」`listKey` |
| 触发字段 | helper FormItem 生成**只读** `type: 'text'` + `suffixIcon: 'search'` + `suffixIconCB: () => actions.openPick<Name>()`（与 §2.2 同一交互基座）；`<Feature>EditActions` 追加 `openPick<Name>: () => void` |
| 选中回填 | 子组件行点击（或确定按钮）`emit('picked', row)`；父组件监听：`pickMap` 逐对 `setFieldValue(<表单字段>, row[<弹窗列>])`；配置了 `pickTable=<子表字段>[:append\|replace]` 时同时回填内嵌表格——`replace` 整体替换、`append` 追加行，行数据按宿主子表列名同名从 `row` 抽取 |

父组件接线（示意）：

```vue
<script setup lang="tsx">
import Pick<Name> from './Pick<Name>.vue';
// @data
const pick<Name>Visible = ref(false);
// @methods
const openPick<Name> = () => { pick<Name>Visible.value = true; };
const onPick<Name> = (row: Recordable) => {
  // pickMap=code:supplierCode;name:supplierName
  setFieldValue('supplierCode', row.code);
  setFieldValue('supplierName', row.name);
  // pickTable=detailList:replace
  setFieldValue('detailList', [pickRowByColumns(row, <detailList列名>)]);
  pick<Name>Visible.value = false;
};
</script>

<template>
  <Pick<Name> v-model:visible="pick<Name>Visible" @picked="onPick<Name>" />
</template>
```

- 校验：生成「确认表」时若 `pick=` 目标小节不存在（画布被删/悬空引用），必须告警并在报告中注明，不得静默跳过
- `pickMap` / `pickTable` 不作为 FormItem 属性，仅写入 actions 回填逻辑

---

## 2.4 附件区块（`## 附件` / tab 内 `### 附件`）

设计器「附件」布局容器导出为 `## 附件 - <标题>`（主画布）或 `### 附件 - <名>`（tab 页内），附参数表：

| 名称 | 展示方式 | 业务类型 | 大小限制 | 提示 |
| 合同附件 | pic | contractAttach | 20 | 只能上传jpg、png格式文件 |

- `展示方式`：`pic` → GvUpload `type="pic"`（全图片）；其余（含空）→ `type="text"`
- `业务类型` → `params.bizType`；空 = 按 feature 推导（`<feature>Attach`）
- `大小限制` → `:max-file-size`（MB，缺省 20）
- `提示` → `tip-text`（仅 pic 时输出）

生成规则（参照 `src/views/demo/demoAttach/DemoAttach.vue`）：

1. 每个附件区块生成 `GvDivider`（label = 小节标题）+ `GvUpload`；主画布区块放页面底部（查询/表格之后），tab 内放对应 TabPane
2. `params` 固定结构：`bizPk`（编辑场景绑 `props.rowData?.id ?? ''`）、`bizType`（上表）、`folder: 'true@<view>.<bizType>@date'`、`isHoldName: 'true'`、`fileKind`（pic → `attachImage` / text → `attachFile`）
3. 已上传附件回显：`import { findUploadedFiles } from '@/api/gv.common'`（公共 API，禁止重新声明，见 api.md §3），`load<Name>Attach()` 方法 + `onMounted`（编辑抽屉场景挂 `init()` / visible watch）串行调用，file-list 映射逻辑同 DemoAttach（url 经 `AppConfig.filePreview` 拼接 + `encodeURI`）
4. **frontendOnly**：不 import api，`file-list` 绑定空数组 ref，仅渲染上传组件

```vue
<GvDivider label="合同附件" />
<GvUpload
  uploadType="upload"
  type="pic"
  :max-file-size="20"
  tip-text="只能上传jpg、png格式文件"
  :params="attachParams"
  :file-list="attachFiles" />
```

---

## 3. 基座：Variant A 纯表单

`## 编辑表单` 仅一个表（无 `###` 子标题）时使用。其余变体由此打增量补丁。

```vue
<!--
 * @title: <模块中文标题>
 * @author: <git user.email>
 * @date: <current YYYY-MM-DD HH:mm:ss>
 * @LastEditors: <git user.name>
 * @LastEditTime: <current YYYY-MM-DD HH:mm:ss>
 * @version: 1.0.1
-->
<script lang="tsx" setup>
import { save<Feature>Api, update<Feature>Api } from '@/api/<apiModule>';
import { crud } from '@/hook/service/useCrud';
import { propTypes, useUtil } from '@/hook/service/useUtil';
import { useNotify } from '@/hook/web/useNotify';
import type { FormInstance } from 'element-plus';
import { ref, watch, computed } from 'vue';
import { create<Feature>EditList } from './helper';

defineOptions({ name: '<Base>Edit' });
const props = defineProps({ visible: propTypes.bool.def(false), rowData: propTypes.object, operateType: propTypes.string, title: propTypes.string });
const emit = defineEmits(['update:visible', 'saved']);
const { message } = useNotify();
// getFormModel 仅在 frontendOnly（§1）与 Variant C 多分区（§5）save 体内用到时解构：const { getFormModel } = useUtil();

const <feature>EditFm = ref<FormInstance>();
const <feature>EditList = ref<FormItem[]>([]);
const formKey = computed(() => (!props.visible ? 'closed' : (props.rowData?.id ?? `add-${props.operateType}`)));
const isShow = computed({ get: () => props.visible, set: (v) => emit('update:visible', v) });

const save<Feature> = async () => {
  const fm = <feature>EditFm.value;
  if (!fm) return;
  try {
    if (props.rowData?.id) { const d = await crud.update(fm, props.rowData.id, update<Feature>Api); if (d) emit('saved', { type: 'update', data: d, rownums: props.rowData?.rownums }); }
    else { const d = await crud.save(fm, save<Feature>Api, true); if (d) emit('saved', { type: 'insert', data: d }); }
  } catch (e) { message(e, 'error'); }
};

const dictCB = (_, __, ___) => {};
const dictClearCB = (_, __, ___) => {};
const init = () => { const row = props.rowData; if (row?.id) crud.setEditValue(<feature>EditList.value, row); else crud.resetEditValue(<feature>EditList.value); };

<feature>EditList.value = create<Feature>EditList({ dictCB, dictClearCB }, props.operateType).value;
watch(() => ({ visible: props.visible, rowId: props.rowData?.id, operateType: props.operateType }), ({ visible }) => { if (visible) init(); });
</script>

<template>
  <div>
    <GvDrawer :title="props.title || (props.rowData?.id ? '编辑' : '新增')" v-model:visible="isShow" size="50%">
      <GvForm :key="formKey" ref="<feature>EditFm" ref-form="<feature>EditFm" :divider="'编辑信息'" :form-list="<feature>EditList" />
      <template #footer>
        <GvButton type="primary" confirm="false" @click="save<Feature>">保存</GvButton>
      </template>
    </GvDrawer>
  </div>
</template>
```

---

## 4. Variant B：主子表 = 基座 + 增量

`subTable: true`（旧版）启用。基座 §3 上做以下补丁：

| 增量点 | 内容 |
| --- | --- |
| import 追加 | `find/save/delete<Feature>DtlApi`、`nextTick`、`create<Feature>EditTableHeadList` |
| @data 追加 | `<feature>DtlTableList`（TableInstance）、`<feature>DtlTableHeadList`、`search<Feature>DtlData`、`masterId = ref<number>(0)` |
| @methods 追加 | Dtl 四方法（见下，B / D 共用） |
| `save<Feature>` 修改 | insert 分支成功后追加 `masterId.value = d.id` |
| init 修改 | 编辑分支：`masterId.value = row.id` + `nextTick(() => find<Feature>Dtl())`；新增分支：`masterId.value = 0`、`search<Feature>DtlData.value = {}` |
| @bizData 追加 | `<feature>DtlTableHeadList.value = create<Feature>EditTableHeadList({ save<Feature>Dtl, delete<Feature>Dtl }).value` |
| template | `size="80%"`；GvForm 后插入子表块（见下） |

Dtl 四方法（B / D 的 table tab 共用，D 中把 `Dtl` 换成 `<TabName>`）：

```typescript
const find<Feature>Dtl = async () => { if (!<feature>DtlTableList.value) return; try { search<Feature>DtlData.value = await crud.searchNoFm(<feature>DtlTableList.value, find<Feature>DtlApi, { <feature>Id: masterId.value }); } catch (e) { message(e, 'error'); } };
const add<Feature>Dtl = () => { if (<feature>DtlTableList.value) search<Feature>DtlData.value.records.unshift({ id: null, <feature>Id: masterId.value }); };
const save<Feature>Dtl = async (row) => { try { const d = await crud.submit(save<Feature>DtlApi, row); if (d) row.id = d.id; } catch (e) { message(e, 'error'); } };
const delete<Feature>Dtl = async (row, idx) => { try { if (row.id) await crud.submit(delete<Feature>DtlApi, { id: row.id }); crud.removeResult(search<Feature>DtlData.value, idx); } catch (e) { message(e, 'error'); } };
```

template 增量（插在 GvForm 与 footer 之间）：

```vue
<div v-show="masterId !== 0">
  <!-- ↓ multi enabled（子表标题带「复选」注解时开启）：加 :multi="true" + @selection-change + selectedRows/selectionChangeCB -->
  <GvTable ref="<feature>DtlTableList" ref-table="<feature>DtlTableList" :table-head="<feature>DtlTableHeadList" :table-data="search<Feature>DtlData">
    <GvButton @click="add<Feature>Dtl()">新增</GvButton>
  </GvTable>
</div>
```

子表复选增量（script）：

```ts
// ↓ multi enabled
const selectedDtlRows = ref<Recordable<any>[]>([]);
const selectionChangeDtlCB = (selection: Recordable<any>[]) => { selectedDtlRows.value = selection; };
```

---

## 5. Variant C：多分区表单 = 基座 + 增量

`## 编辑` 下含 **≥2 个 `（GvForm）` 子区**时启用。`（GvDescriptions）` 子区为只读块（§2.1），**不计入**子区数——1 个 GvForm + 1 个 GvDescriptions 仍走 Variant A 基座 + §2.1 增量。每个 GvForm 子区生成一对 `Fm` / `List` 与一个 `:divider` = 子标题文本的 `GvForm`。

| 增量点 | 内容 |
| --- | --- |
| import | `create<Feature>EditList` 换成 `create<Feature><Section1>List, create<Feature><Section2>List, …` |
| @data | 单个 `<feature>EditFm` / `<feature>EditList` 换成每子区一对 `<feature><Section>Fm` / `<feature><Section>List` |
| `save<Feature>` 主体替换 | 多分区版（见下，C / D 共用） |
| init 修改 | 每子区 `crud.setEditValue(<feature><Section>List.value, row)` / `crud.resetEditValue(...)` |
| @bizData | 每子区工厂独立赋值（各收 `(actions, props.operateType)`） |
| template | GvForm ×N：首区 `:key="formKey"`，其余 `:key="`${formKey}-<section>`"`，`:divider` = 各子标题文本 |

`save<Feature>` 多分区版（C / D 共用）：

```typescript
const save<Feature> = async () => {
  const fm1 = <feature><S1>Fm.value;
  const fm2 = <feature><S2>Fm.value;
  if (!fm1 || !fm2) return;
  try {
    await Promise.all([fm1.validate(), fm2.validate()]);
    const model = { ...getFormModel(fm1), ...getFormModel(fm2) };
    if (props.rowData?.id) { const d = await crud.submit((datas) => update<Feature>Api(props.rowData.id, datas), model); if (d) emit('saved', { type: 'update', data: { ...props.rowData, ...d }, rownums: props.rowData?.rownums }); }
    else { const d = await crud.submit(save<Feature>Api, model); if (d) emit('saved', { type: 'insert', data: d }); }
  } catch (e) { message(e, 'error'); }
};
```

> 多分区**不**用 `crud.checkForms` / `formRefs`：逐子区 `fm.validate()` 校验，`getFormModel` 合并模型后 `crud.submit` 提交（`crud.save / crud.update` 只读取单个表单内部 model，无法合并多分区）。

---

## 6. Variant D：多分区 + 多 Tab = Variant C 增量 + 下列增量

`## 编辑` 含多个 `###` 子标题**且**含 `## 标签页` 时启用。先打 §5（Variant C）全部增量，再打：

| 增量点 | 内容 |
| --- | --- |
| import 追加 | Tab 相关 API（`find/save/delete<Feature><TabName>Api` 按需）+ `create<Feature><TabName>TableHeadList` / `create<Feature><TabName>List` |
| @data 追加 | `activeTab = ref('<第一个 tab 的 name>')`；table tab：`<feature><Tab>TableList` / `...TableHeadList` / `search<Feature><Tab>Data`；form tab：`<feature><Tab>Fm` / `...List`；`masterId = ref<number>(0)` |
| `save<Feature>` 修改 | insert 分支成功后追加 `masterId.value = d.id` |
| @methods 追加 | table tab：§4「Dtl 四方法」换 `<TabName>` 复用；form tab：`save<Feature><TabName>`（见下）；`handleTabClick` |
| init 修改 | 编辑分支：`masterId.value = row.id` + 各 form tab `setEditValue` + `nextTick` 拉各 table tab；新增分支：`masterId = 0`、清空 table tab 数据、各 form tab `resetEditValue` |
| @bizData 追加 | Tab 工厂赋值（table 收 actions、form 收 `{ dictCB, dictClearCB }`） |
| template | C 的各 GvForm 之后插入 `<GvTabs>` 块（见下） |

form tab 保存方法：

```typescript
const save<Feature><TabName> = async () => {
  const fm = <feature><TabName>Fm.value;
  if (!fm) return;
  try {
    const model = getFormModel(fm) || {};
    const d = await crud.submit(save<Feature><TabName>Api, { <feature>Id: masterId.value, ...model });
    if (d) message('保存成功', 'success');
  } catch (e) { message(e, 'error'); }
};
const handleTabClick = (tab: TabsPaneContext) => { activeTab.value = tab.paneName as string; };
```

template 增量（`GvTabs` 插在 GvForm 分区之后、footer 之前）：

```vue
<GvTabs v-model="activeTab" @tab-click="handleTabClick">
  <GvTabPane name="orderDtl" :label="'订单明细'">
    <div v-show="masterId !== 0">
      <GvTable ref="<feature>OrderDtlTableList" ref-table="<feature>OrderDtlTableList" :table-head="<feature>OrderDtlTableHeadList" :table-data="search<Feature>OrderDtlData">
        <GvButton @click="add<Feature>OrderDtl()">新增</GvButton>  <!-- 工具栏按钮从 buttons 生成 -->
      </GvTable>
    </div>
  </GvTabPane>
  <GvTabPane name="remark" :label="'备注信息'">
    <GvForm ref="<feature>RemarkInfoFm" ref-form="<feature>RemarkInfoFm" :divider="'备注信息'" :form-list="<feature>RemarkInfoList" />
    <div class="form-actions"><GvButton type="primary" @click="save<Feature>RemarkInfo()">保存</GvButton></div>
  </GvTabPane>
</GvTabs>
```

---

## 7. Tab 页类型（`## 标签页`）

每个 Tab 根据 `type` 生成（完整 YAML 示例见 [config-parser.md](../config-parser.md#29-多-tab-页) / [config-template.md](../config-template.md#多分区编辑--多-tab-页)）：

| type | 生成内容 | 数据 |
| ---- | -------- | ---- |
| `table` | `GvTable` + 工具栏按钮（`buttons` 生成），`v-show="masterId !== 0"` | `crud.searchNoFm` 按 masterId 拉取；工厂 `create<Feature><TabName>TableHeadList` |
| `form` | `GvForm` + 保存按钮（`buttons` 生成），始终显示 | `crud.setEditValue` / `crud.resetEditValue` 回填，`crud.submit(api)` 保存；工厂 `create<Feature><TabName>List` |

---

## 8. 规则

- 容器：`GvDrawer` / `GvDialog`；Props 用 `useUtil().propTypes`
- `@hook`：`useI18n` + `useNotify`（`i18n: false` 时省略，见 [\_common.md §2](_common.md#2-i18n-开关)）
- `@watch`：`({ visible }) => { if (visible) init(); }`
- Variant B/D：`v-show="masterId !== 0"`，`size="80%"`
- Footer 按钮：按 `## 按钮` 配置生成，省略时默认 `保存`
- frontendOnly / dictCB：见 [\_common.md](_common.md)
