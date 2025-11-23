<template>
  <div class="app-container">
    <!-- 查询条件 -->
    <el-form v-show="showSearch" ref="queryRef" :inline="true" :model="queryParams" label-width="68px">
      <el-form-item label="商品名称" prop="skuName">
        <el-input v-model="queryParams.skuName" clearable placeholder="请输入商品名称" @keyup.enter="handleQuery"/>
      </el-form-item>

      <el-form-item>
        <el-button icon="Search" type="primary" @click="handleQuery">搜索</el-button>

        <el-button icon="Refresh" @click="resetQuery">重置</el-button>

      </el-form-item>

    </el-form>

    <el-row :gutter="10" class="mb8">
      <el-col :span="1.5">
        <el-button
            v-hasPermi="['manage:sku:add']"
            icon="Plus"
            plain
            type="primary"
            @click="handleAdd"
        >新增
        </el-button>
      </el-col>
      <el-col :span="1.5">
        <el-button
            v-hasPermi="['manage:sku:edit']"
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
            v-hasPermi="['manage:sku:remove']"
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
            v-hasPermi="['manage:sku:export']"
            icon="Download"
            plain
            type="warning"
            @click="handleExport"
        >导出
        </el-button>
      </el-col>
      <!--  导入按钮-->
      <el-col :span="1.5">
        <el-button v-hasPermi="['manage:sku:add']" icon="Upload" plain type="warning" @click="handleExcelImport">导入
        </el-button>

      </el-col>
      <right-toolbar v-model:showSearch="showSearch" @queryTable="getList"></right-toolbar>
    </el-row>

    <!-- 列表展示 -->
    <el-table v-loading="loading" :data="skuList" @selection-change="handleSelectionChange">
      <el-table-column align="center" type="selection" width="55"/>
      <el-table-column align="center" label="序号" prop="skuId" type="index" width="50"/>
      <el-table-column align="center" label="商品名称" prop="skuName"/>
      <el-table-column align="center" label="商品图片" prop="skuImage" width="100">
        <template #default="scope">
          <image-preview :height="50" :src="scope.row.skuImage" :width="50"/>
        </template>

      </el-table-column>

      <el-table-column align="center" label="品牌" prop="brandName"/>
      <el-table-column align="center" label="规格" prop="unit"/>
      <el-table-column align="center" label="商品价格" prop="price">
        <template #default="scope">
          <el-tag>{{ scope.row.price / 100 }}元</el-tag>

        </template>

      </el-table-column>
      <el-table-column align="center" label="商品类型" prop="classId">
        <template #default="scope">
          <div v-for="item in skuClassList" :key="item.classI">
            <span v-if="item.classId == scope.row.classId">{{ item.className }}</span>

          </div>

        </template>

      </el-table-column>

      <el-table-column align="center" label="创建时间" prop="createTime" width="180">
        <template #default="scope">
          <span>{{ parseTime(scope.row.createTime, '{y}-{m}-{d} {h}:{i}:{s}') }}</span>

        </template>

      </el-table-column>

      <el-table-column align="center" class-name="small-padding fixed-width" label="操作">
        <template #default="scope">
          <el-button v-hasPermi="['manage:sku:edit']" link type="primary"
                     @click="handleUpdate(scope.row)">修改
          </el-button>

          <el-button v-hasPermi="['manage:sku:remove']" link type="primary"
                     @click="handleDelete(scope.row)">删除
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

    <!-- 添加或修改商品管理对话框 -->
    <el-dialog v-model="open" :title="title" append-to-body width="500px">
      <el-form ref="skuRef" :model="form" :rules="rules" label-width="80px">
        <el-form-item label="商品名称" prop="skuName">
          <el-input v-model="form.skuName" placeholder="请输入商品名称"/>
        </el-form-item>

        <el-form-item label="品牌" prop="brandName">
          <el-input v-model="form.brandName" placeholder="请输入品牌"/>
        </el-form-item>

        <el-form-item label="商品价格" prop="price">
          <el-input-number v-model="form.price" :max="999.99" :min="0.01" :precision="2" :step="0.5"
                           placeholder="请输入"/>
          元
        </el-form-item>

        <el-form-item label="商品类型" prop="classId">
          <!-- <el-input v-model="form.classId" placeholder="请输入商品类型Id" /> -->
          <el-select v-model="form.classId" placeholder="请选择商品类型">
            <el-option
                v-for="item in skuClassList"
                :key="item.classId"
                :label="item.className"
                :value="item.classId"
            />
          </el-select>

        </el-form-item>

        <el-form-item label="规格" prop="unit">
          <el-input v-model="form.unit" placeholder="请输入规格"/>
        </el-form-item>

        <el-form-item label="商品图片" prop="skuImage">
          <image-upload v-model="form.skuImage"/>
        </el-form-item>

      </el-form>


      <template #footer>
        <div class="dialog-footer">
          <el-button type="primary" @click="submitForm">确 定</el-button>

          <el-button @click="cancel">取 消</el-button>

        </div>

      </template>

    </el-dialog>

    <!-- 数据导入对话框 -->
    <el-dialog v-model="excelOpen" append-to-body title="数据导入" width="400px">
      <el-upload ref="uploadRef" :action="uploadExcelUrl"
                 :auto-upload="false"
                 :before-upload="handleBeforeUpload"
                 :headers="headers"
                 :limit="1"
                 :on-error="handleUploadError"
                 :on-success="handleUploadSuccess"
                 class="upload-demo">
        <template #trigger>
          <el-button type="primary">上传文件</el-button>

        </template>

        <el-button class="ml-3" type="success" @click="submitUpload">
          上传
        </el-button>

        <template #tip>
          <div class="el-upload__tip">
            上传文件仅支持，xls/xlsx格式，文件大小不得超过1M
          </div>

        </template>

      </el-upload>

    </el-dialog>

  </div>
</template>

<script name="Sku" setup>
import {addSku, delSku, getSku, listSku, updateSku,} from "@/api/manage/sku";
import {listSkuClass} from "@/api/manage/skuClass";
import {loadAllParams} from "@/api/page";
import {getToken} from "@/utils/auth";

const {proxy} = getCurrentInstance();

const skuList = ref([]);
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
    skuName: null,
    classId: null,
  },
  rules: {
    skuName: [
      {
        required: true, message: "商品名称不能为空", trigger: "blur"
      }
    ],
    skuImage: [
      {
        required: true, message: "商品图片不能为空", trigger: "blur"
      }
    ],
    brandName: [
      {
        required: true, message: "品牌不能为空", trigger: "blur"
      }
    ],
    unit: [
      {
        required: true, message: "规格(净含量)不能为空", trigger: "blur"
      }
    ],
    price: [
      {
        required: true, message: "商品价格，单位分不能为空", trigger: "blur"
      }
    ],
    classId: [
      {
        required: true, message: "商品类型Id不能为空", trigger: "blur"
      }
    ],
  }
});

const {queryParams, form, rules} = toRefs(data);

/** 查询商品管理列表 */
function getList() {
  loading.value = true;
  listSku(queryParams.value).then(response => {
    skuList.value = response.rows;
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
    skuId: null,
    skuName: null,
    skuImage: null,
    brandName: null,
    unit: null,
    price: null,
    classId: null,
    isDiscount: null,
    createTime: null,
    updateTime: null
  };
  proxy.resetForm("skuRef");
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
  ids.value = selection.map(item => item.skuId);
  single.value = selection.length != 1;
  multiple.value = !selection.length;
}

/** 新增按钮操作 */
function handleAdd() {
  reset();
  open.value = true;
  title.value = "添加商品管理";
}

/** 修改按钮操作 */
function handleUpdate(row) {
  reset();
  const _skuId = row.skuId || ids.value
  getSku(_skuId).then(response => {
    form.value = response.data;
    form.value.price /= 100;
    open.value = true;
    title.value = "修改商品管理";
  });
}

/** 提交按钮 */
function submitForm() {
  proxy.$refs["skuRef"].validate(valid => {
    if (valid) {
      // 将价格单位从元转换回分
      form.value.price *= 100;
      if (form.value.skuId != null) {
        updateSku(form.value).then(response => {
          proxy.$modal.msgSuccess("修改成功");
          open.value = false;
          getList();
        });
      } else {
        addSku(form.value).then(response => {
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
  const _skuIds = row.skuId || ids.value;
  proxy.$modal.confirm('是否确认删除商品管理编号为"' + _skuIds + '"的数据项？')
      .then(function () {
        return delSku(_skuIds);
      }).then(() => {
    getList();
    proxy.$modal.msgSuccess("删除成功");
  }).catch(() => {
  });
}


/** 导出按钮操作 */
function handleExport() {
  proxy.download('manage/sku/export', {
    ...queryParams.value
  }, `sku_${new Date().getTime()}.xlsx`)
}

/* 查询商品类型列表 */
const skuClassList = ref([]);

function getSkuClassList() {
  listSkuClass(loadAllParams).then(response => {
    skuClassList.value = response.rows;
  });
}

/* 打开数据导入对话框 */
const excelOpen = ref(false);

function handleExcelImport() {
  excelOpen.value = true;
}

/* 上传地址 */
const uploadExcelUrl = ref(import.meta.env.VITE_APP_BASE_API + "/manage/sku/import"); // 上传excel文件地址
/* 上传请求头 */
const headers = ref({Authorization: "Bearer " + getToken()});

/* 上传excel */
const uploadRef = ref({});

function submitUpload() {
  uploadRef.value.submit()
}

const props = defineProps({
  modelValue: [String, Object, Array],
  // 大小限制(MB)
  fileSize: {
    type: Number,
    default: 1,
  },
  // 文件类型, 例如["xls", "xlsx"]
  fileType: {
    type: Array,
    default: () => ["xls", "xlsx"],
  },
});

// 上传前loading加载
function handleBeforeUpload(file) {
  let isExcel = false;
  if (props.fileType.length) {
    let fileExtension = "";
    if (file.name.lastIndexOf(".") > -1) {
      fileExtension = file.name.slice(file.name.lastIndexOf(".") + 1);
    }
    isExcel = props.fileType.some(type => {
      if (file.type.indexOf(type) > -1) return true;
      if (fileExtension && fileExtension.indexOf(type) > -1) return true;
      return false;
    });
  }
  if (!isExcel) {
    proxy.$modal.msgError(
        `文件格式不正确, 请上传${props.fileType.join("/")}格式文件!`
    );
    return false;
  }
  if (props.fileSize) {
    const isLt = file.size / 1024 / 1024 < props.fileSize;
    if (!isLt) {
      proxy.$modal.msgError(`上传excel大小不能超过 ${props.fileSize} MB!`);
      return false;
    }
  }
  proxy.$modal.loading("正在上传excel，请稍候...");
}

// 上传失败
function handleUploadError() {
  proxy.$modal.msgError("上传excel失败");
  uploadRef.value.clearFiles();
  proxy.$modal.closeLoading();
}

// 上传成功回调
function handleUploadSuccess(res, file) {
  if (res.code === 200) {
    proxy.$modal.msgSuccess("上传excel成功");
    excelOpen.value = false;
    getList();
  } else {
    proxy.$modal.msgError("res.msg");
  }
  uploadRef.value.clearFiles();
  proxy.$modal.closeLoading();
}

getSkuClassList();

getList();
</script>
