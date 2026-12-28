# ServiceImpl 模板

生成 `service/{feature}/impl/{ApiName}ServiceImpl.java`（`{ApiName}` = 请求上下文去 `/` 转 PascalCase，驼峰保留）。**仅实现 Step 1.3 选中的方法。**

风格对齐 `guava-admin-starter` 的 `SysUserServiceImpl.java`（4 空格、Allman 大括号、注入字段带 `/** xxx */` 注释、Javadoc 带 `<p>`）。

## 类骨架

```java
package com.guava.{module}.service.{feature}.impl;

// ↓ only if 导出:
import cn.hutool.core.util.ArrayUtil;
import com.baomidou.mybatisplus.core.metadata.IPage;
import com.baomidou.mybatisplus.core.metadata.OrderItem;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import com.guava.{module}.constant.SysConstants;
import com.guava.{module}.repository.{Entity}Mapper;
import com.guava.{module}.service.{feature}.{ApiName}Service;
import com.guava.component.utils.bean.Map2ObjUtil;
import com.guava.entity.po.{Entity}PO;
import com.guava.platform.exception.BizCode;
import com.guava.platform.service.ExcelApiService;
import com.guava.platform.service.TransResultService;
import com.guava.platform.utils.iassert.AssertMyUtil;
import jakarta.annotation.Resource;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

import static cn.hutool.core.text.CharSequenceUtil.isNotEmpty;
import static com.baomidou.mybatisplus.core.toolkit.ObjectUtils.isEmpty;
import static com.guava.platform.utils.common.MyUtil.getConditionsWhere;
import static com.guava.platform.utils.common.MyUtil.getValue;

/**
 * <p>{中文模块名}服务实现类</p>
 *
 * @author {git user.name} <{git user.email}>
 * @since {yyyy/M/d}
 */
@Service
@Slf4j
public class {ApiName}ServiceImpl implements {ApiName}Service
{
    /** {中文名}mapper */
    @Resource
    private {Entity}Mapper {entity}Mapper;
    /** 结果转换服务 */
    @Resource
    private TransResultService transResultService;
    // ↓ only if 导出:
    /** excel导出服务 */
    @Resource
    private ExcelApiService excelApiService;

    /**
     * <p>结果集字典转换配置</p>
     *
     * @return java.util.HashMap<java.lang.String,java.lang.String>
     * @since {yyyy/M/d}
     */
    private HashMap<String, String> getTransHash()
    {
        HashMap<String, String> transHash = HashMap.newHashMap(16);
        // ↓ 从 md 「### 字典翻译」小节逐条写入（field：transValue），一律引用 SysConstants 常量，禁止内联字符串
        transHash.put("status", SysConstants.YXZT);
        transHash.put("createTime", SysConstants.DATE_SIMPLE_DATE_TIME);
        return transHash;
    }
```

> `getTransHash()` 规则详见 [conventions.md §字典翻译](../conventions.md)；常量缺失先补到 `com.guava.{module}.constant.SysConstants`（对齐 guava-admin-starter 模式）；无 `### 字典翻译` 小节时仅保留 `createTime`。
```

## 方法实现（按选中操作生成）

### 查询

```java
    /** <p>查询{中文名}信息</p> @since {yyyy/M/d} */
    @Override
    public IPage<Map<String, Object>> find{Entity}(Page<Map<String, Object>> page, String conditions)
    {
        // 设置默认排序：优先按 ### 列表数据表 该列表的「排序：别名.字段 DESC/ASC」行生成（多条 = 多个 OrderItem，按行序 addOrder）
        OrderItem oi = new OrderItem();
        oi.setColumn("{table_alias}.create_time");   // ← 排序列（无排序行时的默认值）
        oi.setAsc(false);
        page.addOrder(oi);
        return transResultService.transResult(
                {entity}Mapper.find{Entity}(page, conditions),
                getTransHash()
        );
    }
```

### 新增

```java
    /** <p>保存{中文名}信息</p> @since {yyyy/M/d} */
    @Override
    public Map<String, Object> save{Entity}(Map<String, Object> param)
    {
        {Entity}PO po = Map2ObjUtil.toObject(param, {Entity}PO.class);
        AssertMyUtil.notNull(po, BizCode.VARIABLE_NOT_NULL, "{entity}PO");
        // ↓ 唯一性等业务校验（按 Step 1.2 备注）
        // Integer exist = {entity}Mapper.checkXxx(po.getXxxField());
        // if (exist != 0) { AssertMyUtil.errMsg("xxx重复"); }
        {entity}Mapper.save(po);
        // todo: 如需同步 Redis/Feign，在此调用
        return transResultService.transResult(po.toMaps(), getTransHash());
    }
```

### 更新

```java
    /** <p>更新{中文名}信息</p> @since {yyyy/M/d} */
    @Override
    public Map<String, Object> update{Entity}(Long {pk}, Map<String, Object> param)
    {
        AssertMyUtil.notNull({pk}, BizCode.METHOD_ARGS_NOTNULL, "{pk}");
        {Entity}PO po = Map2ObjUtil.toObject(param, {Entity}PO.class);
        AssertMyUtil.notNull(po, BizCode.VARIABLE_NOT_NULL, "{entity}PO");
        po.set{Pk}({pk});
        {entity}Mapper.updateById(po);
        // todo: 如需同步 Redis/Feign，在此调用
        return transResultService.transResult(po.toMaps(), getTransHash());
    }
```

> **po.set 入参类型转换**：`po.setXxx(param.get("field"))` 需要类型转换时，直接调用 Hutool `Convert`（`import cn.hutool.core.convert.Convert;`），**不要在 ServiceImpl 中单独生成 `getDecimal(Object)` / `getBigDecimal(Object)` / `getInteger(Object)` / `getLong(Object)` 等私有类型转换辅助方法再调用**（`Convert` 已实现该功能）。例：`po.setMonthTargetQty(Convert.toBigDecimal(param.get("monthTargetQty")));`（其他场景如导出参数、SQL 条件取值仍按原规则用 `MyUtil.getValue`）：

| PO 字段类型 | 写法（默认值为 `null` 的简写或显式两参均可） |
|-------------|--------------------------------------------|
| `BigDecimal` | `Convert.toBigDecimal(param.get("monthTargetQty"))` |
| `Long` | `Convert.toLong(param.get("field"), null)` |
| `Integer` | `Convert.toInt(param.get("field"), null)` |
| `Double` | `Convert.toDouble(param.get("field"), null)` |
| `Boolean` | `Convert.toBool(param.get("field"), null)` |
| `String` | `Convert.toStr(param.get("field"))` |

局部更新保留原值写法：`origin.setAreaUsage(params.containsKey("areaUsage") ? Convert.toInt(param.get("areaUsage"), null) : origin.getAreaUsage());`（参考 `WarehouseAreaServiceImpl`）。

### 删除

```java
    /** <p>删除{中文名}</p> @since {yyyy/M/d} */
    @Override
    public Integer remove{Entity}(Long {pk})
    {
        AssertMyUtil.notNull({pk}, BizCode.VARIABLE_NOT_NULL, "{pk}");
        return {entity}Mapper.deleteById({pk});
    }
```

### 状态变更（按「服务逻辑描述」标记生成）

```java
    /** <p>更新{中文名}状态</p> @since {yyyy/M/d} */
    @Override
    public Map<String, Object> update{Entity}Status(Long {pk}, Integer status)
    {
        AssertMyUtil.notNull({pk}, BizCode.VARIABLE_NOT_NULL, "{pk}");
        {Entity}PO po = new {Entity}PO();
        po.set{Pk}({pk});
        po.setStatus(status);
        {entity}Mapper.updateById(po);
        return transResultService.transResult(po.toMaps(), getTransHash());
    }
```

### 导出（按「服务逻辑描述」标记生成）

接口声明 `throws IOException`（见 service.md），实现**收窄 throws**——实现体内不抛出受检异常时不写 `throws`，也不需要 `java.io.IOException` import：

```java
    /** <p>导出{中文名}信息</p> @since {yyyy/M/d} */
    @Override
    public void export{Entity}Data(HttpServletResponse response, String fileName, Map<String, Object> params)
    {
        String header = getValue(params.get("header"));
        String param = getValue(params.get("params"));
        String qc = getConditionsWhere(param, null);
        List<List<String>> headList = new ArrayList<>();
        List<String> headFields = excelApiService.toHeader(header, headList);
        String fields = ArrayUtil.join(headFields.toArray(), ",");
        List<Map<String, Object>> dataList = {entity}Mapper.export{Entity}(fields, qc);
        excelApiService.export(response, fileName, headFields, headList, dataList, getTransHash());
    }
```

> - 需要补 import `java.util.ArrayList`
> - 前端 GvExportDialog 提交的 `params` 键是查询条件 JSON 字符串（`filterConditions` 序列化），先 `getValue(params.get("params"))` 取出再 `getConditionsWhere(param, null)`——与参考 `SysUserServiceImpl.exportUserData` 一致
> - `{entity}Mapper.export{Entity}(fields, qc)` 对应 Mapper 接口 `@SelectProvider({Entity}SqlProvider.class)` 方法与 SqlProvider 导出 SQL（见 [search-conditions.md §导出 SQL](search-conditions.md#导出-sql)）；导出时 Mapper / SqlProvider 为必生成项，不受「默认不生成 Mapper」限制（见 [_shared.md 覆盖策略](../_shared.md)）
> - 前端按钮若带特殊查询语义（如部门含子孙、多选拼接），按 `### 服务逻辑描述` / `### 列表数据表` 声明追加处理逻辑，参考 `exportUserData` 的 deptId 子孙部门 IN 拼接

## 实现要点

| 场景         | 模式                                                                                          |
| ------------ | --------------------------------------------------------------------------------------------- |
| Map → PO     | `Map2ObjUtil.toObject(param, XxxPO.class)`（手动 `po.setXxx(param.get(...))` 时用 `Convert.toBigDecimal/toInt/toLong` 等转换，禁止自造 `getDecimal` 等转换方法） |
| 参数校验     | `AssertMyUtil.notNull / notEmpty / errMsg`                                                    |
| 查询结果翻译 | `transResultService.transResult(data, getTransHash())`                                        |
| PO → 返回    | `po.toMaps()` 再翻译                                                                          |
| 排序         | `OrderItem` + `page.addOrder(oi)`                                                             |
| 唯一校验     | Mapper 自定义方法 + `AssertMyUtil.errMsg`                                                     |
| 新建 Map     | `HashMap.newHashMap(16)`（JDK 25）                                                            |
| 导出         | `excelApiService.toHeader(header, headList)` → `ArrayUtil.join` → Mapper 导出查询 → `export` |

## 关键规则

> 通用风格（Javadoc `<p>` + 标准 `@param`/`@return`/`@throws`/`@since`、Allman、4 空格、static import、`HashMap.newHashMap(16)`、throws 收窄、框架优先）见 [conventions.md](../conventions.md)，此处只列 ServiceImpl 特有规则：

- `getTransHash()` 必须覆盖 Step 1.1/1.2 中所有字典和日期字段
- 查询方法必须设置默认排序（`OrderItem` + `page.addOrder(oi)`）：排序列优先取 `### 列表数据表` 该列表的「排序」行（多条按行序生成多个 OrderItem），无排序行时默认 `{主表别名}.create_time DESC`
- 新增/更新后返回翻译后的 Map：`transResultService.transResult(po.toMaps(), getTransHash())`
- 复杂业务逻辑（Redis 同步、级联操作）用 `// todo:` 标注，不臆造 Feign 接口
- 手动 `po.setXxx(param.get("field"))` 时类型转换统一用 Hutool `Convert`（如 `Convert.toBigDecimal(param.get("monthTargetQty"))`、`Convert.toLong(param.get("id"), null)`），禁止生成 `getDecimal` 等私有转换方法
- 仅实现选中操作，不生成空方法
