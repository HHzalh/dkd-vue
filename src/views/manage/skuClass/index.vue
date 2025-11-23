<template>
  <div class="app-container">
    <el-form v-show="showSearch" ref="queryRef" :inline="true" :model="queryParams" label-width="68px">
      <el-form-item label="商品类型" prop="className">
        <el-input
            v-model="queryParams.className"
            clearable
            placeholder="请输入商品类型"
            @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item>
        <el-button icon="Search" type="primary" @click="handleQuery">搜索</el-button>
        <el-button icon="Refresh" @click="resetQuery">重置</el-button>
      </el-form-item>
    </el-form>

    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button
            v-hasPermi="['manage:skuClass:add']"
            icon="Plus"
            plain
            type="primary"
            @click="handleAdd"
        >新增
        </el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button
            v-hasPermi="['manage:skuClass:edit']"
            :disabled="single"
            icon="Edit"
            plain
            type="success"
            @click="handleUpdate"
        >修改
        </el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button
            v-hasPermi="['manage:skuClass:remove']"
            :disabled="multiple"
            icon="Delete"
            plain
            type="danger"
            @click="handleDelete"
        >删除
        </el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button
            v-hasPermi="['manage:skuClass:export']"
            icon="Download"
            plain
            type="warning"
            @click="handleExport"
        >导出
        </el-button>
      </el-col>
      <right-toolbar v-model:showSearch="showSearch" @queryTable="getList"></right-toolbar>
    </el-row>

    <!-- 列表展示 -->
    <el-table v-loading="loading" :data="skuClassList" @selection-change="handleSelectionChange">
      <el-table-column align="center" type="selection" width="55"/>
      <el-table-column align="center" label="序号" prop="classId" type="index" width="50"/>
      <el-table-column align="center" label="商品类型" prop="className"/>
      <el-table-column align="center" class-name="small-padding fixed-width" label="操作">
        <template #default="scope">
          <el-button v-hasPermi="['manage:skuClass:edit']" link type="primary" @click="handleUpdate(scope.row)">修改
          </el-button>

          <el-button v-hasPermi="['manage:skuClass:remove']" link type="primary" @click="handleDelete(scope.row)">删除
          </el-button>

        </template>

      </el-table-column>

    </el-table>

    <pagination
        v-show="total>0"
        v-model:limit="queryParams.pageSize"
        v-model:page="queryParams.pageNum"
        :total="total"
        @pagination="getList"
    />

    <!-- 添加或修改商品类型对话框 -->
    <el-dialog v-model="open" :title="title" append-to-body width="500px">
      <el-form ref="skuClassRef" :model="form" :rules="rules" label-width="80px">
        <el-form-item label="商品类型" prop="className">
          <el-input v-model="form.className" placeholder="请输入商品类型"/>
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button type="primary" @click="submitForm">确 定</el-button>
          <el-button @click="cancel">取 消</el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script name="SkuClass" setup>
import {addSkuClass, delSkuClass, getSkuClass, listSkuClass, updateSkuClass} from "@/api/manage/skuClass";

const {proxy} = getCurrentInstance();

const skuClassList = ref([]);
const open = ref(false);
const loading = ref(true);
const showSearch = ref(true);
const ids = ref([]);
const single = ref(true);
const multiple = ref(true);
const total = ref(0);
const title = ref("");

const data = reactive({
  form: {},
  queryParams: {
    pageNum: 1,
    pageSize: 10,
    className: null,
  },
  rules: {
    className: [
      {
        required: true, message: "商品类型不能为空", trigger: "blur"
      }
    ],
  }
});

const {queryParams, form, rules} = toRefs(data);

/** 查询商品类型列表 */
function getList() {
  loading.value = true;
  listSkuClass(queryParams.value).then(response => {
    skuClassList.value = response.rows;
    total.value = response.total;
    loading.value = false;
  });
}

// 取消按钮
function cancel() {
  open.value = false;
  reset();
}

// 表单重置
function reset() {
  form.value = {
    classId: null,
    className: null,
    parentId: null
  };
  proxy.resetForm("skuClassRef");
}

/** 搜索按钮操作 */
function handleQuery() {
  queryParams.value.pageNum = 1;
  getList();
}

/** 重置按钮操作 */
function resetQuery() {
  proxy.resetForm("queryRef");
  handleQuery();
}

// 多选框选中数据
function handleSelectionChange(selection) {
  ids.value = selection.map(item => item.classId);
  single.value = selection.length != 1;
  multiple.value = !selection.length;
}

/** 新增按钮操作 */
function handleAdd() {
  reset();
  open.value = true;
  title.value = "添加商品类型";
}

/** 修改按钮操作 */
function handleUpdate(row) {
  reset();
  const _classId = row.classId || ids.value
  getSkuClass(_classId).then(response => {
    form.value = response.data;
    open.value = true;
    title.value = "修改商品类型";
  });
}

/** 提交按钮 */
function submitForm() {
  proxy.$refs["skuClassRef"].validate(valid => {
    if (valid) {
      if (form.value.classId != null) {
        updateSkuClass(form.value).then(response => {
          proxy.$modal.msgSuccess("修改成功");
          open.value = false;
          getList();
        });
      } else {
        addSkuClass(form.value).then(response => {
          proxy.$modal.msgSuccess("新增成功");
          open.value = false;
          getList();
        });
      }
    }
  });
}

/** 删除按钮操作 */
function handleDelete(row) {
  const _classIds = row.classId || ids.value;
  proxy.$modal.confirm('是否确认删除商品类型编号为"' + _classIds + '"的数据项？')
      .then(function () {
        return delSkuClass(_classIds);
      }).then(() => {
    getList();
    proxy.$modal.msgSuccess("删除成功");
  }).catch(() => {
  });
}

/** 导出按钮操作 */
function handleExport() {
  proxy.download('manage/skuClass/export', {
    ...queryParams.value
  }, `skuClass_${new Date().getTime()}.xlsx`)
}

getList();
</script>
