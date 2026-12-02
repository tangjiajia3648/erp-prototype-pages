<template>
  <div
    :class="[
      'workspace',
      { 'budget-flow-workspace': prototypeVariant === 'flow-template' },
    ]"
  >
    <aside class="task-rail">
      <div class="rail-title">业务工作台</div>
      <button
        :class="{ active: activeView === 'list' }"
        @click="switchView('list')"
      >
        <List /> 分销产品预算
      </button>
      <button
        :class="{ active: activeView === 'contract' }"
        @click="openContractPrototype"
      >
        <DocumentChecked /> 合同管理
      </button>
      <button
        :class="{ active: activeView === 'saleOrders' }"
        @click="switchView('saleOrders')"
      >
        <Document /> 销售订单
      </button>
      <button
        :class="{ active: activeView === 'purchaseOrders' }"
        @click="switchView('purchaseOrders')"
      >
        <Document /> 采购订单
      </button>
    </aside>

    <main class="stage">
      <div class="business-tabs" role="tablist" aria-label="已打开的业务页面">
        <button
          v-for="tab in tabs"
          :key="tab.key"
          :class="{ active: activeTab === tab.key }"
          role="tab"
          @click="activateTab(tab.key)"
        >
          {{ tab.title }}
          <Close
            v-if="tab.closable"
            class="tab-close"
            @click.stop="requestClose(tab.key)"
          />
        </button>
        <div class="approval-launch">
          <el-badge :value="approvalCounts.pending" :hidden="!approvalCounts.pending"
            ><button
              class="approval-shortcut"
              title="我的审批"
              @click="switchView('approval')"
            >
              <Checked /><span>我的审批</span>
            </button></el-badge
          >
        </div>
      </div>

      <section
        v-if="activeView === 'list' && !currentDocument"
        class="list-page"
      >
        <header class="page-heading">
          <div><h1>分销产品预算</h1></div>
          <el-button type="primary" :icon="Plus" @click="openDocument('create')"
            >新建预算</el-button
          >
        </header>
        <div class="prototype-list-scope-note"><InfoFilled /><span><b>原型范围说明：</b>该列表沿用正式系统现状，仅作为进入新建、编辑、详情和审批页面的入口；本次不调整列表字段、筛选和操作。</span></div>
        <div class="filters">
          <el-segmented
            v-model="listStatus"
            :options="['全部', '审批中', '审批完成', '草稿']"
          />
          <el-input
            v-model="keyword"
            clearable
            placeholder="预算单编号 / 供应商 / 责任人"
            :prefix-icon="Search"
          />
          <el-button :icon="Filter" @click="advancedSearchVisible = true"
            >高级搜索</el-button
          >
          <el-button :icon="Setting">自定义列</el-button>
        </div>
        <el-table :data="filteredBudgets" border stripe>
          <el-table-column type="selection" width="50" fixed="left" />
          <el-table-column type="index" label="序号" width="60" fixed="left" />
          <el-table-column
            v-for="column in listColumns"
            :key="column.prop"
            :prop="column.prop"
            :label="column.label"
            :min-width="column.width || 120"
            :align="column.align"
            :fixed="column.fixed"
            show-overflow-tooltip
          >
            <template #default="{ row }">
              <el-link
                v-if="column.prop === 'code'"
                type="primary"
                @click="openDocument('detail', row)"
                >{{ row.code }}</el-link
              >
              <el-tag
                v-else-if="column.prop === 'status'"
                :type="statusType(row.status)"
                effect="light"
                >{{ row.status }}</el-tag
              >
              <span v-else>{{ row[column.prop] ?? "-" }}</span>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="130" fixed="right">
            <template #default="{ row }">
              <el-dropdown trigger="click"
                ><el-button link type="primary">业务操作<ArrowDown /></el-button
                ><template #dropdown
                  ><el-dropdown-menu
                    ><el-dropdown-item @click="openDocument('detail', row)"
                      >查看详情</el-dropdown-item
                    ><el-dropdown-item
                      v-if="row.status === '草稿'"
                      @click="openDocument('edit', row)"
                      >编辑预算</el-dropdown-item
                    ><el-dropdown-item
                      v-if="row.status === '审批完成'"
                      divided
                      @click="openContractDraft(row, 'purchase')"
                      >创建采购合同</el-dropdown-item
                    ><el-dropdown-item
                      v-if="row.status === '审批完成'"
                      @click="openContractDraft(row, 'sale')"
                      >创建销售合同</el-dropdown-item
                    ><el-dropdown-item
                      v-if="row.status === '审批完成'"
                      divided
                      @click="openOrderDraft(row, 'purchase')"
                      >创建采购订单</el-dropdown-item
                    ><el-dropdown-item
                      v-if="row.status === '审批完成'"
                      @click="openOrderDraft(row, 'sale')"
                      >创建销售订单</el-dropdown-item
                    ></el-dropdown-menu
                  ></template
                ></el-dropdown
              >
            </template>
          </el-table-column>
        </el-table>
      </section>

      <section
        v-else-if="activeView === 'saleOrders' && !activeOrderPage"
        class="list-page order-list-page"
      >
        <header class="page-heading">
          <div>
            <h1>销售订单</h1>
            <p>关注客户订单的发货、开票和收款执行情况</p>
          </div>
          <el-button
            type="primary"
            :icon="Plus"
            @click="openManualOrder('sale')"
            >新增销售订单</el-button
          >
        </header>
        <div class="prototype-list-scope-note"><InfoFilled /><span><b>原型范围说明：</b>该列表沿用正式系统现状，仅作为进入新建、编辑、详情和审批页面的入口；本次不调整列表字段、筛选和操作。</span></div>
        <div class="filters">
          <el-segmented
            v-model="saleOrderStatus"
            :options="['全部', '草稿', '审批中', '待发货', '已完成']"
          /><el-input
            v-model="orderKeyword"
            clearable
            placeholder="订单编号 / 客户 / 销售责任人"
            :prefix-icon="Search"
          /><el-button :icon="Filter">高级搜索</el-button
          ><el-button :icon="Setting">自定义列</el-button>
        </div>
        <el-table :data="saleOrderRows" border stripe
          ><el-table-column
            type="selection"
            width="44"
            fixed="left"
          /><el-table-column
            type="index"
            label="序号"
            width="55"
            fixed="left"
          /><el-table-column
            prop="code"
            label="单据编号"
            min-width="170"
            fixed="left"
            ><template #default="{ row }"
              ><el-link type="primary" :underline="false" @click="openOrderDetail(row, 'sale')">{{ row.code }}</el-link></template
            ></el-table-column
          ><el-table-column prop="status" label="单据状态" width="100"
            ><template #default="{ row }"
              ><el-tag
                :type="
                  row.status === '已完成'
                    ? 'success'
                    : row.status === '审批中'
                      ? 'warning'
                      : 'info'
                "
                >{{ row.status }}</el-tag
              ></template
            ></el-table-column
          ><el-table-column
            prop="contractSituation"
            label="合同情况"
            width="120"
          /><el-table-column
            prop="budgetCode"
            label="关联预算单"
            min-width="165"
            ><template #default="{ row }"
              ><el-link v-if="row.budgetCode !== '-'" type="primary" :underline="false" @click="openBudgetByCode(row.budgetCode)">{{
                row.budgetCode
              }}</el-link
              ><span v-else>-</span></template
            ></el-table-column
          ><el-table-column prop="customer" label="客户" min-width="190" show-overflow-tooltip
            ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openSupplierDetail(row.customer, 'customer')">{{ row.customer }}</el-link></template></el-table-column><el-table-column
            prop="businessType"
            label="业务类型"
            width="125"
          /><el-table-column
            prop="businessUnit"
            label="业务单元"
            width="120"
          /><el-table-column
            prop="salesman"
            label="销售责任人"
            width="95"
            ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openOwnerDetail(row.salesman)">{{ row.salesman }}</el-link></template></el-table-column><el-table-column
            prop="billTime"
            label="账期(天)"
            width="85"
            align="right"
          /><el-table-column
            prop="contractCode"
            label="合同编号"
            min-width="165"
          /><el-table-column
            prop="department"
            label="部门"
            width="100"
          /><el-table-column
            prop="created"
            label="制单时间"
            width="160"
          /><el-table-column
            prop="invoiceType"
            label="发票类型"
            width="105"
          /><el-table-column
            prop="amount"
            label="订单金额"
            width="125"
            align="right"
          /><el-table-column
            prop="outboundAmount"
            label="已发货金额"
            width="125"
            align="right"
          /><el-table-column
            prop="invoiceAmount"
            label="发票金额"
            width="120"
            align="right"
          /><el-table-column
            prop="paidAmount"
            label="已收款金额"
            width="125"
            align="right"
          /><el-table-column label="操作" width="110" fixed="right"
            ><template #default="{ row }"
              ><el-dropdown trigger="click"
                ><el-button link type="primary">业务操作<ArrowDown /></el-button
                ><template #dropdown
                  ><el-dropdown-menu
                    ><el-dropdown-item @click="openOrderDetail(row, 'sale')"
                      >查看详情</el-dropdown-item
                    ><el-dropdown-item
                      v-if="row.status === '审批中'"
                      divided
                      @click="openOrderApproval(row, 'sale')"
                      >查看审批</el-dropdown-item
                    ></el-dropdown-menu
                  ></template
                ></el-dropdown
              >
            </template></el-table-column
          ></el-table
        >
      </section>

      <section
        v-else-if="activeView === 'purchaseOrders' && !activeOrderPage"
        class="list-page order-list-page"
      >
        <header class="page-heading">
          <div>
            <h1>采购订单</h1>
            <p>关注供应商订单的到货、入库、付款和价保情况</p>
          </div>
          <el-button
            type="primary"
            :icon="Plus"
            @click="openManualOrder('purchase')"
            >新增采购订单</el-button
          >
        </header>
        <div class="prototype-list-scope-note"><InfoFilled /><span><b>原型范围说明：</b>该列表沿用正式系统现状，仅作为进入新建、编辑、详情和审批页面的入口；本次不调整列表字段、筛选和操作。</span></div>
        <div class="filters">
          <el-segmented
            v-model="purchaseOrderStatus"
            :options="['全部', '草稿', '审批中', '待入库', '入库中', '完成']"
          /><el-input
            v-model="orderKeyword"
            clearable
            placeholder="订单编号 / 供应商 / 责任人"
            :prefix-icon="Search"
          /><el-button :icon="Filter">高级搜索</el-button
          ><el-button :icon="Setting">自定义列</el-button>
        </div>
        <el-table :data="purchaseOrderRows" border stripe
          ><el-table-column
            type="selection"
            width="44"
            fixed="left"
          /><el-table-column
            type="index"
            label="序号"
            width="55"
            fixed="left"
          /><el-table-column
            prop="code"
            label="单据编号"
            min-width="170"
            fixed="left"
            ><template #default="{ row }"
              ><el-link type="primary" :underline="false" @click="openOrderDetail(row, 'purchase')">{{ row.code }}</el-link></template
            ></el-table-column
          ><el-table-column
            prop="contractSituation"
            label="合同情况"
            width="120"
          /><el-table-column
            prop="directDelivery"
            label="是否直发"
            width="90"
          /><el-table-column prop="status" label="单据状态" width="100"
            ><template #default="{ row }"
              ><el-tag
                :type="
                  row.status === '完成'
                    ? 'success'
                    : row.status === '审批中'
                      ? 'warning'
                      : 'info'
                "
                >{{ row.status }}</el-tag
              ></template
            ></el-table-column
          ><el-table-column prop="budgetCode" label="关联预算单" min-width="165"
            ><template #default="{ row }"><el-link v-if="row.budgetCode && row.budgetCode !== '-'" type="primary" :underline="false" @click="openBudgetByCode(row.budgetCode)">{{ row.budgetCode }}</el-link><span v-else>—</span></template></el-table-column><el-table-column
            prop="businessType"
            label="业务类型"
            width="125"
          /><el-table-column
            prop="entity"
            label="合同签署主体"
            min-width="170"
          /><el-table-column
            prop="supplier"
            label="供应商"
            min-width="180"
            show-overflow-tooltip
            ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openSupplierDetail(row.supplier, 'supplier')">{{ row.supplier }}</el-link></template></el-table-column><el-table-column
            prop="purchaseOwner"
            label="采购责任人"
            width="110"
            ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openOwnerDetail(row.purchaseOwner)">{{ row.purchaseOwner }}</el-link></template></el-table-column><el-table-column
            prop="saleOwner"
            label="销售责任人"
            width="110"
            ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openOwnerDetail(row.saleOwner)">{{ row.saleOwner }}</el-link></template></el-table-column><el-table-column
            prop="billTime"
            label="账期(天)"
            width="85"
            align="right"
          /><el-table-column
            prop="contractCode"
            label="合同编号"
            min-width="165"
          /><el-table-column
            prop="amount"
            label="订单金额"
            width="125"
            align="right"
          /><el-table-column
            prop="priceProtection"
            label="价保"
            width="110"
            align="right"
          /><el-table-column
            prop="discount"
            label="折扣"
            width="110"
            align="right"
          /><el-table-column
            prop="inboundAmount"
            label="入库金额"
            width="120"
            align="right"
          /><el-table-column
            prop="invoiceAmount"
            label="发票金额"
            width="120"
            align="right"
          /><el-table-column
            prop="paidAmount"
            label="已付金额"
            width="120"
            align="right"
          /><el-table-column
            prop="payStatus"
            label="付款状态"
            width="100"
          /><el-table-column label="操作" width="110" fixed="right"
            ><template #default="{ row }"
              ><el-button link type="primary" @click="openOrderDetail(row, 'purchase')">查看详情</el-button></template
            ></el-table-column
          ></el-table
        >
      </section>

      <section
        v-else-if="activeView === 'approval' && !currentDocument"
        class="approval-center"
      >
        <header class="page-heading">
          <div><h1>我的审批</h1></div>
          <el-button :icon="Refresh" @click="resetApprovalFilters"
            >重置筛选</el-button
          >
        </header>
        <div class="prototype-list-scope-note"><InfoFilled /><span><b>原型范围说明：</b>该列表沿用正式系统现状，仅作为进入新建、编辑、详情和审批页面的入口；本次不调整列表字段、筛选和操作。</span></div>
        <el-tabs v-model="approvalTab">
          <el-tab-pane
            :label="`待办 ${approvalCounts.pending}`"
            name="pending"
          />
          <el-tab-pane :label="`已办 ${approvalCounts.done}`" name="done" />
          <el-tab-pane :label="`我提交的 ${approvalCounts.mine}`" name="mine" />
        </el-tabs>
        <div class="approval-filters">
          <el-select
            v-model="approvalFilters.businessType"
            clearable
            placeholder="全部业务类型"
            ><el-option
              v-for="type in approvalBusinessTypes"
              :key="type"
              :label="type"
              :value="type"
          /></el-select>
          <el-select
            v-model="approvalFilters.department"
            clearable
            placeholder="全部所属部门"
            ><el-option
              v-for="dept in approvalDepartments"
              :key="dept"
              :label="dept"
              :value="dept"
          /></el-select>
          <el-date-picker
            v-model="approvalFilters.dateRange"
            type="daterange"
            value-format="YYYY-MM-DD"
            start-placeholder="提交开始日期"
            end-placeholder="提交结束日期"
          />
          <el-input
            v-model="approvalFilters.keyword"
            clearable
            :prefix-icon="Search"
            placeholder="单据编号 / 申请人 / 企业名称"
          />
        </div>
        <el-table
          :data="filteredApprovalItems"
          border
          stripe
          height="calc(100% - 138px)"
        >
          <el-table-column type="index" label="序号" width="60" />
          <el-table-column
            prop="businessType"
            label="业务类型"
            min-width="140"
          />
          <el-table-column prop="title" label="审批事项" min-width="160" />
          <el-table-column prop="code" label="单据编号" min-width="180"
            ><template #default="{ row }"
              ><el-link type="primary" @click="handleApprovalOpen(row)">{{
                row.code
              }}</el-link></template
            ></el-table-column
          >
          <el-table-column
            prop="supplier"
            label="供应商/客户"
            min-width="190"
            show-overflow-tooltip
          />
          <el-table-column prop="applicant" label="申请人" width="100" />
          <el-table-column prop="department" label="所属部门" width="130" />
          <el-table-column
            prop="currentNode"
            label="当前审批节点"
            min-width="150"
          />
          <el-table-column
            prop="submittedAt"
            label="提交审批时间"
            width="170"
            sortable
          />
          <el-table-column prop="statusLabel" label="状态" width="110"
            ><template #default="{ row }"
              ><el-tag
                :type="
                  row.state === 'pending'
                    ? 'warning'
                    : row.state === 'done'
                      ? 'success'
                      : 'info'
                "
                >{{ row.statusLabel }}</el-tag
              ></template
            ></el-table-column
          >
          <el-table-column label="操作" width="100" fixed="right"
            ><template #default="{ row }"
              ><el-button
                link
                type="primary"
                @click="handleApprovalOpen(row)"
                >{{ row.state === "pending" ? "去审批" : "查看" }}</el-button
              ></template
            ></el-table-column
          >
        </el-table>
      </section>

      <section
        v-else-if="
          activeView === 'contract' &&
          !currentDocument &&
          !activeContractPage &&
          !activeContractChangePage &&
          !activeContractEditPage &&
          !activeSupplierPage &&
          !activeOrderPage
        "
        class="list-page contract-management-page"
      >
        <header class="page-heading">
          <div>
            <h1>合同管理</h1>
            <p>统一管理采购合同、销售合同及其关联业务</p>
          </div>
        </header>
        <div class="prototype-list-scope-note"><InfoFilled /><span><b>原型范围说明：</b>该列表沿用正式系统现状，仅作为进入新建、编辑、详情和审批页面的入口；本次不调整列表字段、筛选和操作。</span></div>
        <div class="filters">
          <el-select
            v-model="contractTypeFilter"
            clearable
            placeholder="合同类型"
            ><el-option label="采购合同" value="purchase" /><el-option
              label="销售合同"
              value="sale" /><el-option
              label="采购销售一体"
              value="combined" /></el-select
          ><el-select
            v-model="contractDocumentTypeFilter"
            clearable
            placeholder="单据类型"
            ><el-option label="原合同" value="original" /><el-option
              label="变更合同"
              value="change" /></el-select
          ><el-select
            v-model="contractStatusFilter"
            clearable
            placeholder="审核状态"
            ><el-option label="待提交" value="待提交" /><el-option
              label="审批中"
              value="审批中" /><el-option
              label="已生效"
              value="已生效" /></el-select
          ><el-badge :value="1"><el-button>待用印合同</el-button></el-badge
          ><el-input
            v-model="contractKeyword"
            clearable
            placeholder="预算单编号 / 合同号 / 客户 / 供应商"
            :prefix-icon="Search"
          /><el-button :icon="Filter">高级搜索</el-button
          ><el-button :icon="Refresh" circle />
        </div>
        <el-table :data="filteredContractRows" border stripe
          ><el-table-column type="selection" width="50" /><el-table-column
            type="index"
            label="序号"
            width="60"
          /><el-table-column prop="code" label="合同编号" min-width="175"
            ><template #default="{ row }"
              ><el-link
                type="primary"
                @click="openContractManagementRow(row, 'detail')"
                >{{ row.code }}</el-link
              ></template
            ></el-table-column
          ><el-table-column label="单据类型" width="100"
            ><template #default="{ row }"><el-tag :type="row.documentType === 'change' ? 'warning' : 'info'">{{ row.documentTypeLabel || '原合同' }}</el-tag></template></el-table-column
          ><el-table-column
            prop="typeLabel"
            label="合同类型"
            width="110"
          /><el-table-column
            prop="enterprise"
            label="供应商/客户"
            min-width="190"
            show-overflow-tooltip
            ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openContractPartyDetail(row.enterprise, row.type)">{{ row.enterprise }}</el-link></template></el-table-column><el-table-column prop="budgetCode" label="关联预算单" min-width="170"
            ><template #default="{ row }"><el-link v-if="row.budgetCode && row.budgetCode !== '-'" type="primary" :underline="false" @click="openBudgetByCode(row.budgetCode)">{{ row.budgetCode }}</el-link><span v-else>—</span></template></el-table-column><el-table-column
            prop="orderCode"
            label="关联订单"
            min-width="170"
          ><template #default="{ row }"><el-link v-if="row.orderCode && row.orderCode !== '-'" type="primary" :underline="false" @click="openLinkedOrderByContract(row)">{{ row.orderCode }}</el-link><span v-else>—</span></template></el-table-column><el-table-column
            prop="amount"
            label="合同金额"
            width="135"
            align="right"
          /><el-table-column
            prop="owner"
            label="责任人"
            width="100"
            ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openOwnerDetail(row.owner)">{{ row.owner }}</el-link></template></el-table-column><el-table-column prop="status" label="状态" width="100"
            ><template #default="{ row }"
              ><el-tag
                :type="
                  row.status === '已生效'
                    ? 'success'
                    : row.status === '审批中'
                      ? 'warning'
                      : row.status === '已作废'
                        ? 'danger'
                        : 'info'
                "
                >{{ row.status }}</el-tag
              ></template
            ></el-table-column
          ><el-table-column
            prop="created"
            label="创建时间"
            width="165"
          /><el-table-column label="操作" width="130" fixed="right"
            ><template #default="{ row }"
              ><el-dropdown
                ><el-button link type="primary">业务操作<ArrowDown /></el-button
                ><template #dropdown
                  ><el-dropdown-menu
                    ><el-dropdown-item
                      @click="openContractManagementRow(row, 'detail')"
                      >查看详情</el-dropdown-item
                    ><el-dropdown-item
                      v-if="row.status === '待提交' && row.documentType !== 'change'"
                      @click="openContractPage('edit', row.type, row)"
                      >编辑合同</el-dropdown-item
                    ></el-dropdown-menu
                  ></template
                ></el-dropdown
              ></template
            ></el-table-column
          ></el-table
        >
      </section>

      <section
        v-else-if="activeView === 'contract' && activeSupplierPage"
        class="document-page supplier-detail-page"
      >
        <header class="document-header">
          <div class="title-block">
            <div class="eyebrow">供应商管理 · 供应商详情</div>
            <h1>
              {{ activeSupplierPage.data.name }}
              <el-tag type="success">启用</el-tag>
            </h1>
            <p>统一社会信用代码：91510100MA6XXXXX · 销售责任人：miya</p>
          </div>
        </header>
        <div class="document-scroll">
          <article
            v-if="activeContractPage.data.status !== '审批中'"
            class="section-card"
          >
            <SectionTitle number="01" title="基础信息" /><el-descriptions
              :column="3"
              border
              ><el-descriptions-item label="供应商名称">{{
                activeSupplierPage.data.name
              }}</el-descriptions-item
              ><el-descriptions-item label="统一社会信用代码"
                >91510100MA6XXXXX</el-descriptions-item
              ><el-descriptions-item label="法定代表人"
                >姜心</el-descriptions-item
              ><el-descriptions-item label="工商名称">{{
                activeSupplierPage.data.name
              }}</el-descriptions-item
              ><el-descriptions-item label="省市区"
                >四川省成都市</el-descriptions-item
              ><el-descriptions-item label="创建时间"
                >2026-08-03 10:03:51</el-descriptions-item
              ></el-descriptions
            >
          </article>
          <article class="section-card">
            <SectionTitle number="02" title="往来金额" />
            <div class="supplier-amount-grid">
              <div v-for="item in supplierAmounts" :key="item.label">
                <span>{{ item.label }}</span
                ><el-link type="primary">{{ item.value }}</el-link
                ><small>查看明细</small>
              </div>
            </div>
          </article>
          <article class="section-card">
            <SectionTitle number="03" title="采购在途" /><el-table
              :data="supplierTransitRows"
              border
              ><el-table-column
                prop="spu"
                label="采购SPU"
                min-width="180" /><el-table-column
                prop="skuCode"
                label="SKU编码"
                width="160" /><el-table-column
                prop="sku"
                label="采购SKU"
                min-width="220" /><el-table-column
                prop="quantity"
                label="在途数量"
                width="110" /><el-table-column
                prop="amount"
                label="在途金额"
                width="130"
                align="right" /><el-table-column
                prop="arrival"
                label="预计到货日期"
                width="140"
            /></el-table>
          </article>
        </div>
      </section>

      <section
        v-else-if="activeView === 'contract' && activeContractPage"
        :class="[
          'document-page',
          'contract-detail-page',
          {
            'contract-approval-view':
              activeContractPage.data.status === '审批中',
            'workbench-collapsed': contractWorkbenchCollapsed,
          },
        ]"
      >
        <header
          :class="[
            'document-header',
            'contract-detail-summary-header',
            {
              'contract-approval-header':
                activeContractPage.data.status === '审批中',
            },
          ]"
        >
          <div class="title-block">
            <div class="eyebrow">
              <span>{{ businessTypeDisplay(activeContractPage.data.budget?.type) }}</span>
            </div>
            <h1>
              <span>{{ contractPageDisplayTitle }}</span>
              <span class="document-title-code">{{ activeContractPage.data.code }}</span>
              <el-tag
                :type="
                  activeContractPage.data.status === '已生效'
                    ? 'success'
                    : activeContractPage.data.status === '已作废'
                      ? 'danger'
                      : 'warning'
                "
                >{{ activeContractPage.data.status }}</el-tag
              >
              <el-tag v-if="activeContractPage.data.hasChange" type="info" effect="plain">已变更</el-tag>
              <el-button
                v-if="contractElectronicSealReady"
                class="contract-title-download-action"
                type="primary"
                link
                @click="downloadElectronicSealFile"
                >下载电子用印文件</el-button
              >
            </h1>
            <p class="document-meta">
              <span
                >{{
                  activeContractPage.data.type === "purchase"
                    ? "供应商"
                    : "客户"
                }}：<el-link type="primary" :underline="false" @click="openContractPartyDetail(activeContractPage.data.enterprise, activeContractPage.data.type)">{{ activeContractPage.data.enterprise }}</el-link></span
              ><span
                >{{
                  activeContractPage.data.type === "purchase"
                    ? "采购责任人"
                    : "销售责任人"
                }}：<el-link type="primary" :underline="false" @click="openOwnerDetail(activeContractPage.data.owner)">{{ activeContractPage.data.owner }}</el-link></span
              ><span
                >合同生成方式：{{
                  contractModeLabel(activeContractPage.data.contractMode)
                }}</span
              ><span
                >用印状态：<strong
                  :class="[
                    'contract-seal-status-value',
                    { completed: activeContractPage.data.sealStatus === '已用印' },
                  ]"
                  >{{ activeContractPage.data.sealStatus || '—' }}</strong
                ></span
              ><span>制单时间：{{ activeContractPage.data.created }}</span
              ><span>最后更新：2026-08-24 10:32</span>
            </p>
            <div
              v-if="activeContractPage.data.status === '审批中'"
              class="contract-approval-metrics"
            >
              <div>
                <span>合同总金额（含税）</span
                ><strong>{{ activeContractPage.data.amount }}</strong>
              </div>
              <div class="contract-term-metric"><span>{{ activeContractPage.data.type === 'purchase' ? '采购账期' : '销售账期' }}</span><strong class="contract-term-chip"><b>{{ contractDetailBillValue }}</b><small v-if="contractDetailBillValue !== '—'">天</small></strong></div>
              <div>
                <span>预算单毛利</span
                ><strong class="positive">¥57,000.00</strong>
              </div>
              <div>
                <span>预算单毛利率</span
                ><strong :class="{ 'margin-rate-abnormal': isBudgetMarginRateAbnormal('18.18%') }">18.18%</strong><small v-if="isBudgetMarginRateAbnormal('18.18%')" class="margin-warning-tag">低于15%</small>
              </div>
              <div>
                <span>低流速商品</span>
                <el-tooltip content="按低流速标记统计SKU种类，同一SKU多行只计1种">
                  <strong :class="['slow-sku-count', { 'slow-sku-warning': slowSkuCount > 0 }]">{{ slowSkuCount }}<small>种</small></strong>
                </el-tooltip>
              </div>
            </div>
          </div>
          <div
            v-if="activeContractPage.data.status !== '审批中'"
            class="contract-detail-header-metrics"
          >
            <div>
              <span>合同总金额（含税）</span
              ><strong>{{ activeContractPage.data.amount }}</strong>
            </div>
            <div class="contract-term-metric"><span>{{ activeContractPage.data.type === 'purchase' ? '采购账期' : '销售账期' }}</span><strong class="contract-term-chip"><b>{{ contractDetailBillValue }}</b><small v-if="contractDetailBillValue !== '—'">天</small></strong></div>
            <div><span>预算单毛利</span><strong>¥57,000.00</strong></div>
            <div><span>预算单毛利率</span><strong :class="{ 'margin-rate-abnormal': isBudgetMarginRateAbnormal('18.18%') }">18.18%</strong><small v-if="isBudgetMarginRateAbnormal('18.18%')" class="margin-warning-tag">低于15%</small></div>
            <div><span>低流速商品</span><el-tooltip content="按低流速标记统计SKU种类，同一SKU多行只计1种"><strong :class="['slow-sku-count', { 'slow-sku-warning': slowSkuCount > 0 }]">{{ slowSkuCount }}<small>种</small></strong></el-tooltip></div>
          </div>
          <div
            v-if="
              activeContractPage.data.status !== '审批中' &&
              activeContractPage.data.status !== '已作废'
            "
            class="budget-create-header-actions contract-detail-actions"
          >
            <el-button
              class="contract-copy-link-action"
              :icon="Link"
              @click="copyActiveContractLink"
              >复制链接</el-button
            >
            <span
              v-if="activeContractPage.data.status === '已生效'"
              class="contract-action-divider"
              aria-hidden="true"
            ></span>
            <el-button
              v-if="activeContractPage.data.status === '已生效'"
              type="primary"
              @click="openContractArchive(activeContractPage.data)"
              >归档</el-button
            >
            <el-button
              v-if="!contractElectronicSealReady && activeContractPage.data.status === '已生效'"
              type="primary"
              @click="requestContractSeal"
              >申请用印</el-button
            >
            <el-button
              type="primary"
              @click="openContractChangePage('create', activeContractPage.data)"
              >变更合同</el-button
            >
          </div>
        </header>
        <div class="approval-page-main">
        <div
          ref="contractDetailScrollArea"
          class="document-scroll"
          @scroll="updateContractDetailCurrentModule"
        >
          <article class="section-card contract-readonly-section">
            <SectionTitle number="01" title="基础信息" />
            <el-form label-position="top" disabled>
              <el-row :gutter="16">
                <el-col :span="6"><el-form-item label="业务类型"><div class="contract-readonly-value">{{ activeContractSourceOrder?.businessType || businessTypeDisplay(activeContractPage.data.budget?.type) }}</div></el-form-item></el-col>
                <el-col v-if="activeContractPage.data.goodsSource === 'salesOrder'" :span="6"><el-form-item label="订单创建方式"><div class="contract-readonly-value">{{ activeContractSourceOrder?.creationMethod || '—' }}</div></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="合同签署主体"><div class="contract-readonly-value">{{ activeContractSourceOrder?.entity || activeContractPage.data.budget?.entity }}</div></el-form-item></el-col>
                <el-col v-if="activeContractPage.data.goodsSource !== 'salesOrder'" :span="6"><el-form-item label="是否属于项目后返行单"><div class="contract-readonly-value">{{ activeContractPage.data.budget?.projectFollowup ? '是' : '否' }}</div></el-form-item></el-col>
                <el-col v-if="activeContractPage.data.goodsSource !== 'salesOrder'" :span="6"><el-form-item label="预算有效期"><div class="contract-readonly-value">{{ activeContractPage.data.budget?.validDays || 60 }} 天</div></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="客户"><el-link class="detail-entity-link" type="primary" :underline="false" @click="openContractPartyDetail(activeContractSourceOrder?.customer || activeContractPage.data.budget?.customer, 'sale')">{{ activeContractSourceOrder?.customer || activeContractPage.data.budget?.customer || '—' }}</el-link></el-form-item></el-col>
                <el-col v-if="activeContractPage.data.type === 'purchase'" :span="6"><el-form-item label="供应商"><el-link type="primary" :underline="false" @click="openContractPartyDetail(activeContractPage.data.enterprise || activeContractPage.data.budget?.supplier, 'purchase')">{{ activeContractPage.data.enterprise || activeContractPage.data.budget?.supplier || '—' }}</el-link></el-form-item></el-col>
                <el-col v-if="activeContractPage.data.type === 'purchase'" :span="6"><el-form-item label="采购责任人"><el-link type="primary" :underline="false" @click="openOwnerDetail(activeContractPage.data.responsible || activeContractPage.data.owner)">{{ activeContractPage.data.responsible || activeContractPage.data.owner || '—' }}</el-link></el-form-item></el-col>
                <el-col v-if="activeContractPage.data.type !== 'purchase'" :span="6"><el-form-item label="责任人"><el-link class="detail-entity-link" type="primary" :underline="false" @click="openOwnerDetail(activeContractSourceOrder?.salesman || activeContractPage.data.budget?.owner || activeContractPage.data.owner)">{{ activeContractSourceOrder?.salesman || activeContractPage.data.budget?.owner || activeContractPage.data.owner || '—' }}</el-link></el-form-item></el-col>
                <el-col v-if="activeContractPage.data.goodsSource === 'salesOrder' && activeContractSourceOrder" :span="6"><el-form-item label="部门"><div class="contract-readonly-value">{{ activeContractSourceOrder.department || '—' }}</div></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="业务单元"><div class="contract-readonly-value">{{ activeContractSourceOrder?.businessUnit && activeContractSourceOrder.businessUnit !== '—' ? activeContractSourceOrder.businessUnit : activeContractPage.data.budget?.businessUnit || '西南业务部' }}</div></el-form-item></el-col>
                <el-col :span="6"><el-form-item label="业务标签"><div class="business-tag-list"><el-tag v-for="tag in (activeContractSourceOrder?.tags?.length ? activeContractSourceOrder.tags : activeContractPage.data.budget?.businessTags || activeContractPage.data.businessTags || ['重点业务'])" :key="tag" type="primary" size="small" effect="light">{{ tag }}</el-tag></div></el-form-item></el-col>
              </el-row>
            </el-form>
          </article>
          <article class="section-card contract-readonly-section contract-related-section-card">
            <SectionTitle number="02" title="关联单据" />
            <div v-if="activeContractPage.data.goodsSource === 'salesOrder' && activeContractSourceOrder" class="contract-source-order-panel">
              <div class="contract-source-order-heading"><strong>销售订单摘要</strong></div>
              <div class="contract-source-order-summary">
                <div><span>销售账期</span><strong>{{ activeContractSourceOrder.billTime }} 天</strong></div>
                <div><span>订单总额</span><strong>{{ activeContractSourceOrder.amount }}</strong></div>
                <div><span>销售订单编号</span><el-link type="primary" :underline="false" @click="openLinkedOrderByContract(activeContractPage.data)">{{ activeContractSourceOrder.code }}</el-link></div>
                <div><span>订单创建方式</span><strong>{{ activeContractSourceOrder.creationMethod }}</strong></div>
              </div>
              <el-collapse v-model="contractSourceOrderPanels" class="contract-source-order-collapse">
                <el-collapse-item name="full-order">
                  <template #title><div class="contract-source-order-collapse-title"><span>{{ contractSourceOrderPanels.includes('full-order') ? '收起完整销售订单信息' : '展开完整销售订单信息' }}</span><small>业务信息、结算与履约、附件与说明、来源销售订单后续任务</small></div></template>
                  <h4 class="contract-source-order-group-title">业务信息</h4>
                  <el-descriptions :column="4" class="contract-source-order-descriptions">
                    <el-descriptions-item label="业务类型">{{ activeContractSourceOrder.businessType }}</el-descriptions-item>
                    <el-descriptions-item label="创建订单方式">{{ activeContractSourceOrder.creationMethod }}</el-descriptions-item>
                    <el-descriptions-item label="关联预算单"><el-link v-if="activeContractSourceOrder.budgetCode !== '—'" type="primary" :underline="false" @click="openBudgetByCode(activeContractSourceOrder.budgetCode)">{{ activeContractSourceOrder.budgetCode }}</el-link><span v-else>—</span></el-descriptions-item>
                    <el-descriptions-item label="客户"><el-link type="primary" :underline="false" @click="openContractPartyDetail(activeContractSourceOrder.customer, 'sale')">{{ activeContractSourceOrder.customer }}</el-link></el-descriptions-item>
                    <el-descriptions-item label="业务员">{{ activeContractSourceOrder.salesman }}</el-descriptions-item>
                    <el-descriptions-item label="合同签署主体">{{ activeContractSourceOrder.entity }}</el-descriptions-item>
                    <el-descriptions-item label="业务单元">{{ activeContractSourceOrder.businessUnit }}</el-descriptions-item>
                    <el-descriptions-item label="业务标签"><el-tag v-for="tag in activeContractSourceOrder.tags" :key="tag" type="primary" effect="light" size="small">{{ tag }}</el-tag><span v-if="!activeContractSourceOrder.tags.length">—</span></el-descriptions-item>
                    <el-descriptions-item label="制单人">{{ activeContractSourceOrder.creator }}</el-descriptions-item>
                    <el-descriptions-item label="制单时间">{{ activeContractSourceOrder.created }}</el-descriptions-item>
                  </el-descriptions>
                  <h4 class="contract-source-order-group-title">结算与履约</h4>
                  <el-descriptions :column="4" class="contract-source-order-descriptions">
                    <el-descriptions-item label="销售账期">{{ activeContractSourceOrder.billTime }} 天</el-descriptions-item>
                    <el-descriptions-item label="订单总额">{{ activeContractSourceOrder.amount }}</el-descriptions-item>
                    <el-descriptions-item label="预收分配到此订单金额">{{ activeContractSourceOrder.prepaymentAllocated }}</el-descriptions-item>
                    <el-descriptions-item label="发票类型">{{ activeContractSourceOrder.invoiceType }}</el-descriptions-item>
                    <el-descriptions-item label="返利">{{ activeContractSourceOrder.rebateAmount }}</el-descriptions-item>
                    <el-descriptions-item label="折扣">{{ activeContractSourceOrder.discountAmount }}</el-descriptions-item>
                    <el-descriptions-item label="价保使用">{{ activeContractSourceOrder.priceProtection }}</el-descriptions-item>
                    <el-descriptions-item label="订单运费">{{ activeContractSourceOrder.freightRemark }}</el-descriptions-item>
                    <el-descriptions-item label="代交货">{{ activeContractSourceOrder.substituteDelivery }}</el-descriptions-item>
                    <el-descriptions-item label="联系人">{{ activeContractSourceOrder.contact }}</el-descriptions-item>
                    <el-descriptions-item label="联系电话">{{ activeContractSourceOrder.phone }}</el-descriptions-item>
                    <el-descriptions-item label="详细地址">{{ activeContractSourceOrder.address }}</el-descriptions-item>
                    <el-descriptions-item label="省市区">{{ activeContractSourceOrder.province }}</el-descriptions-item>
                  </el-descriptions>
                  <h4 class="contract-source-order-group-title">附件与说明</h4>
                  <el-descriptions :column="2" class="contract-source-order-descriptions">
                    <el-descriptions-item label="附件">{{ activeContractSourceOrder.attachment }}</el-descriptions-item>
                    <el-descriptions-item label="备注">{{ activeContractSourceOrder.remark }}</el-descriptions-item>
                  </el-descriptions>
                  <h4 class="contract-source-order-group-title">来源销售订单后续任务</h4>
                  <el-descriptions :column="2" class="contract-source-order-descriptions">
                    <el-descriptions-item label="自动生成对账单">{{ activeContractSourceOrder.autoSettlement }}</el-descriptions-item>
                    <el-descriptions-item label="自动生成收款通知">{{ activeContractSourceOrder.autoPaymentNotice }}</el-descriptions-item>
                  </el-descriptions>
                </el-collapse-item>
              </el-collapse>
            </div>
            <div v-else class="linked-budget-summary contract-budget-title-summary">
              <div><span>预算单编号</span><el-link type="primary" :underline="false" @click="openBudgetByCode(activeContractPage.data.budgetCode)">{{ activeContractPage.data.budgetCode }}</el-link></div>
              <div><span>预算有效期（天）</span><strong>{{ activeContractPage.data.budget?.validDays || 60 }}</strong></div>
              <div><span>预计销售收入</span><strong>¥356,000.00</strong></div>
              <div><span>预计采购成本</span><strong>¥299,000.00</strong></div>
              <div><span>预计毛利</span><strong>¥61,900.00</strong></div>
              <div><span>预期毛利率</span><strong :class="{ 'margin-rate-abnormal': isBudgetMarginRateAbnormal('17.39%') }">17.39%</strong><small v-if="isBudgetMarginRateAbnormal('17.39%')" class="margin-warning-tag">低于15%</small></div>
            </div>
            <el-collapse v-if="activeContractPage.data.goodsSource !== 'salesOrder'" v-model="contractDetailBudgetPanels" class="secondary-contract-info detail-budget-collapse budget-detail-accordion"
              ><el-collapse-item name="budget-full" class="budget-disclosure-item"
                ><template #title><div class="budget-disclosure-title"><span>{{ contractDetailBudgetPanels.includes('budget-full') ? '收起完整预算单信息' : '展开完整预算单信息' }}</span><small>计划信息（含附件与适用说明）、完整收益测算</small></div></template
                ><div class="split-panel contract-budget-plan">
                  <div>
                    <h4 class="contract-subtitle">计划信息</h4>
                    <el-form label-position="top" disabled
                      ><el-row :gutter="16"
                        ><el-col :span="12"
                          ><el-form-item label="采购账期"
                            ><el-input
                              model-value="30 天" /></el-form-item></el-col
                        ><el-col :span="12"
                          ><el-form-item label="预计付款日期"
                            ><el-input
                              model-value="2026-09-20" /></el-form-item></el-col
                        ><el-col :span="12"
                          ><el-form-item label="最长销售周期"
                            ><el-input
                              model-value="45 天" /></el-form-item></el-col
                        ><el-col :span="12"
                          ><el-form-item label="市场环境说明"
                            ><el-input
                              model-value="价格稳定" /></el-form-item></el-col
                        ><el-col :span="12"
                          ><el-form-item label="预计项目单毛利回补总额"
                            ><el-input
                              model-value="¥0.00" /></el-form-item></el-col
                        ><el-col :span="24"
                          ><el-form-item label="利润说明"
                            ><el-input
                              model-value="价格及毛利测算依据预算单"
                              type="textarea"
                              :rows="2" /></el-form-item></el-col
                        ></el-row
                    ></el-form>
                    <div class="embedded-budget-attachments"><h5>附件（{{ budgetAttachmentExamples.length }}）</h5><div class="budget-file-list"><div v-for="file in budgetAttachmentExamples" :key="file.name" class="file-row"><Document /><div><b :title="file.name">{{ file.name }}</b><span>{{ file.size }} · 李然上传 · 演示附件</span></div><el-button link type="primary" @click="ElMessage.info('演示附件，尚未接入真实文件预览')">预览</el-button><el-button link @click="ElMessage.info('演示附件，暂无真实文件可下载')">下载</el-button></div></div></div>
                    <div v-if="activeContractPage.data.budget?.marketEnvironment === '其他'" class="embedded-budget-note"><b>其他说明：</b>{{ activeContractPage.data.budget?.otherDescription || '—' }}</div>
                  </div>
                  <div class="metrics">
                    <h4 class="contract-subtitle">收益测算</h4>
                    <div class="metric-grid">
                      <div
                        v-for="metric in metrics"
                        :key="metric.label"
                        :class="{ warning: metric.warning }"
                      >
                        <span>{{ metric.label }}</span
                        ><strong>{{ metric.value }}</strong
                        ><small v-if="metric.note">{{ metric.note }}</small>
                      </div>
                    </div>
                  </div>
                </div></el-collapse-item
              ></el-collapse
            >
          </article>
          <article class="section-card contract-readonly-section">
            <SectionTitle
              number="03"
              :title="
                activeContractPage.data.type === 'purchase'
                  ? '采购清单'
                  : '销售清单'
              "
            />
            <div
              v-if="activeContractPage.data.status === '审批中' && activeContractPage.data.type !== 'purchase'"
              class="contract-local-attention"
            >
              <WarningFilled /><span
                >本次清单存在1项预算差异，请重点核对数量与价格。</span
              >
            </div>
            <GoodsDetailTabs ref="contractDetailGoodsTabs" :main-label="activeContractPage.data.type === 'purchase' ? '采购清单' : '销售清单'">
             <el-table :data="visibleContractDetailGoods" border size="small"
               ><el-table-column type="index" label="序号" width="58" fixed="left" />
               <el-table-column label="商品信息" min-width="420" fixed="left">
                 <template #default="{ row }">
                   <div class="order-goods-product-stack">
                     <div><small>SPU名称</small><el-tag v-if="isLowFlowGoods(row)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag><b>{{ row.spuName }}</b></div>
                     <div><small>SKU名称</small><span>{{ row.skuName }}</span></div>
                     <div><small>SKU编码</small><span>{{ row.skuCode || '—' }}</span></div>
                   </div>
                 </template>
               </el-table-column><el-table-column
                prop="specModel"
                label="配置说明"
                min-width="150"
              /><el-table-column
                prop="budgetQuantity"
                label="预算数量"
                width="100"
                align="right"
              /><el-table-column v-if="activeContractPage.data.type === 'purchase'" prop="firstInboundDate" label="首批入库时间" width="130"
              /><el-table-column v-if="activeContractPage.data.type === 'purchase'" prop="turnoverMonths" label="预计周转/月" width="115" align="right"
              /><el-table-column v-if="activeContractPage.data.type === 'purchase'" prop="goodsStatus" label="商品状态" width="110"><template #default="{ row }"><el-tag v-if="row.goodsStatus === '低流速'" type="warning" effect="plain">低流速</el-tag><span v-else>{{ row.goodsStatus }}</span></template></el-table-column
              /><el-table-column label="本次数量" width="100" align="right"
                ><template #default="{ row }"
                  ><el-link type="primary" @click="contractDetailGoodsTabs?.openItem(row)"
                    >{{ row.purchaseQuantity }}</el-link
                  ></template></el-table-column
              ><el-table-column label="库存数量" width="100" align="right"
                ><template #default="{ row }"
                  ><el-link type="primary" @click="contractDetailGoodsTabs?.openInventory(row)"
                    >{{ row.stock }}</el-link
                  ></template></el-table-column
              ><el-table-column
                :prop="
                  activeContractPage.data.type === 'purchase'
                    ? 'purchaseAmount'
                    : 'salePrice'
                "
                :label="
                  activeContractPage.data.type === 'purchase'
                    ? '单台采购价'
                    : '单台销售价'
                "
                width="120"
                align="right"
              /><el-table-column label="合计金额" width="130" align="right"
                ><template #default="{ row }"
                  >¥{{
                    (
                      row.purchaseQuantity *
                      (activeContractPage.data.type === "purchase"
                        ? row.purchaseAmount
                        : row.salePrice)
                    ).toLocaleString()
                  }}</template
                ></el-table-column
              ></el-table
            >
            <div v-if="contractDetailGoods.length > contractGoodsDefaultVisibleCount" class="order-goods-display-toggle">
              <el-button link type="primary" @click="contractGoodsExpanded = !contractGoodsExpanded">
                {{ contractGoodsExpanded ? '收起' : `展开全部（共${contractDetailGoods.length}项，另有${contractDetailGoods.length - contractGoodsDefaultVisibleCount}项）` }}
              </el-button>
              <span>当前展示前 {{ contractGoodsExpanded ? contractDetailGoods.length : contractGoodsDefaultVisibleCount }} 项</span>
            </div>
            <div class="goods-table-summary">
              <span>SKU种类：{{ contractDetailGoods.length }}</span>
              <span>合计数量：{{ contractDetailGoodsTotalQuantity }}</span>
              <span>合计金额：{{ formatContractMoney(contractDetailGoodsTotalAmount) }}</span>
            </div>
            </GoodsDetailTabs>
          </article>
          <article
            class="section-card contract-detail-info contract-content-group contract-readonly-section"
          >
            <SectionTitle number="04" title="合同信息" />
            <el-form label-position="top" disabled
              ><el-row :gutter="16" class="contract-detail-info-grid"
                ><el-col :span="8"
                  ><el-form-item label="合同情况"
                    ><div class="contract-readonly-value">{{ contractModeLabel(activeContractPage.data.contractMode) }}</div></el-form-item></el-col
                ><template
                  v-if="activeContractPage.data.contractMode === 'framework'"
                  ><el-col :span="24" class="contract-field-group-title">合同文件</el-col
                  ><el-col :span="8"
                    ><el-form-item label="框架协议编号"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.frameworkCode || 'KJXY-2026-0086' }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="框架协议附件"
                      ><div class="readonly-link-field">
                        <el-link type="primary">框架协议正文.pdf</el-link
                        ><span>↗</span>
                      </div></el-form-item
                    ></el-col
                  ><el-col v-if="activeContractPage.data.type === 'purchase'" :span="24" class="contract-field-group-title">金额与结算</el-col
                  ><el-col v-if="activeContractPage.data.type === 'purchase'" :span="8"
                    ><el-form-item label="采购账期"><div class="contract-readonly-value">{{ contractDetailBillTime }}</div></el-form-item></el-col
                  ><el-col v-if="activeContractPage.data.type === 'purchase'" :span="8"
                    ><el-form-item label="付款方式"><div class="contract-readonly-value">{{ activeContractPage.data.payWay || '货到付款' }}</div></el-form-item></el-col
                  ></template
                ><template v-else
                  ><el-col :span="24" class="contract-field-group-title"
                    >金额与结算</el-col
                  ><el-col :span="8"
                    ><el-form-item label="合同总金额（含税）"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.amount }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="合同总金额（不含税）"
                      ><div class="contract-readonly-value">{{ formatContractMoney(contractDetailNetAmount) }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="合同税额"
                      ><div class="contract-readonly-value">{{ formatContractMoney(contractDetailTaxAmount) }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="合同税率情况"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.taxRate || '—' }}</div></el-form-item></el-col
                   ><el-col :span="8"
                     ><el-form-item label="付款方式"
                       ><div class="contract-readonly-value">{{ activeContractPage.data.payWay || (activeContractPage.data.type === 'purchase' ? '货到付款' : '款到发货') }}</div></el-form-item></el-col
                   ><el-col v-if="activeContractPage.data.contractMode === 'generated'" :span="24" class="contract-detail-settlement-field"
                     ><PurchaseContractInfoFields v-if="activeContractPage.data.type === 'purchase'" :model="activeContractPage.data" section="settlement" :amount="activeContractPage.data.amount" readonly
                     /><SaleContractInfoFields v-else :model="activeContractPage.data" section="settlement" :amount="activeContractPage.data.amount" readonly
                   /></el-col></template
                ><template v-if="activeContractPage.data.contractMode === 'generated'"
                  ><el-col :span="24" class="contract-field-group-title">交付与履约</el-col
                  ><el-col :span="24" class="contract-detail-delivery-grid"
                    ><PurchaseContractInfoFields v-if="activeContractPage.data.type === 'purchase'" :model="activeContractPage.data" section="delivery" :amount="activeContractPage.data.amount" readonly
                    /><SaleContractInfoFields v-else :model="activeContractPage.data" section="delivery" :amount="activeContractPage.data.amount" readonly
                  /></el-col></template
                ><template v-if="activeContractPage.data.contractMode !== 'framework'"
                  ><el-col :span="24" class="contract-field-group-title">用印信息</el-col
                  ><el-col :span="8"
                    ><el-form-item label="用印方式"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.printingMethod || '—' }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="用印情况"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.printingSituation || '—' }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="印章需求"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.sealRequirements || '—' }}</div></el-form-item></el-col
                  ><el-col v-if="activeContractPage.data.sealRequirements === '其他'" :span="8"
                    ><el-form-item label="其他用印说明"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.otherSealRemark || '—' }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="审批后自动用印"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.autoSeal ? '是' : '否' }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="是否需要邮寄"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.needMail ? '是' : '否' }}</div></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="收件人信息"
                      ><div class="contract-readonly-value">{{ activeContractPage.data.receiveInfo || '—' }}</div></el-form-item></el-col
                ></template></el-row></el-form>
          <section class="contract-file-detail-section contract-nested-files">
            <h4 v-if="activeContractPage.data.contractMode !== 'framework'" class="contract-content-subtitle">合同文件</h4>
            <div v-else class="contract-file-tertiary-label">订单证明文件</div>
            <div
              v-if="activeContractPage.data.status === '审批中'"
              class="contract-local-status"
            >
              <InfoFilled /><span
                >审批时优先核对AI识别变更内容和印章配置结果。</span
              >
            </div>
            <el-table :data="activeContractPage.data.files || contractFiles" border size="small"
              ><el-table-column label="文件名" min-width="210"
                ><template #default="{ row }"
                  ><el-link type="primary" @click="previewContractFile(row)">{{
                    activeContractPage.data.type === 'sale' && row.name.includes('采购合同') ? row.name.replace('采购合同', '销售合同') : row.name
                  }}</el-link
                  ><el-dropdown trigger="click"
                    ><el-button
                      link
                      type="primary"
                      class="file-download-trigger"
                      ><ArrowDown /></el-button
                    ><template #dropdown
                      ><el-dropdown-menu
                        ><el-dropdown-item>预览文件</el-dropdown-item
                        ><el-dropdown-item
                          >下载文件</el-dropdown-item
                        ></el-dropdown-menu
                      ></template
                    ></el-dropdown
                  ></template
                ></el-table-column
              ><el-table-column prop="size" label="大小" width="90" />
              <el-table-column
                v-if="activeContractPage.data.contractMode !== 'framework'"
                prop="companyTemplate"
                label="是否公司模板"
                width="125"
                ><template #default="{ row }"
                  ><el-tag
                    :type="
                      row.companyTemplate === '是'
                        ? 'success'
                        : row.companyTemplate === '识别中'
                          ? 'warning'
                          : 'info'
                    "
                    >{{ row.companyTemplate }}</el-tag
                  ></template
                ></el-table-column
              ><el-table-column
                v-if="activeContractPage.data.contractMode === 'upload'"
                prop="sealConfigured"
                label="是否配置印章"
                width="125"
                ><template #default="{ row }"
                  ><el-tag :type="row.sealConfigured ? 'success' : 'info'">{{
                    row.sealConfigured ? "是" : "否"
                  }}</el-tag></template
                ></el-table-column
              ><el-table-column
                v-if="activeContractPage.data.contractMode === 'upload'"
                prop="sealCount"
                label="配置印章数量"
                width="125"
                align="center" /><el-table-column
                prop="history"
                label="历史附件"
                width="95" /><el-table-column
                v-if="activeContractPage.data.contractMode !== 'framework'"
                prop="aiChange"
                label="AI识别文件变更内容"
                min-width="210"
                show-overflow-tooltip /><el-table-column
                v-if="activeContractPage.data.type === 'sale' && activeContractPage.data.contractMode !== 'framework'"
                prop="counterpartySealed"
                label="对方已用印"
                width="105"
            /></el-table>
            <div class="contract-other-module">
              <div class="contract-field-group-title">附件与说明</div>
              <el-form label-position="top"><el-form-item label="备注"><div class="contract-readonly-value">{{ activeContractPage.data.remark || '—' }}</div></el-form-item></el-form>
              <div v-if="activeContractPage.data.contractMode !== 'framework'" class="contract-supporting-files">
                <div class="supporting-file-heading"><strong>附件</strong></div>
                <div v-if="(activeContractPage.data.otherFiles || contractDetailOtherFiles).length" class="supporting-file-list"><div v-for="file in (activeContractPage.data.otherFiles || contractDetailOtherFiles)" :key="file.name" class="supporting-file-row"><Document /><span :title="file.name">{{ file.name }}</span><small>{{ file.size }}</small><el-button link type="primary" @click="previewContractFile(file)">预览</el-button><el-button link @click="ElMessage.info('演示附件，暂无真实文件可下载')">下载</el-button></div></div>
                <div v-else class="supporting-file-empty">暂无附件</div>
              </div>
            </div>
          </section>
          </article>
          <article
            v-if="activeContractPage.data.type === 'purchase'"
            class="section-card contract-readonly-section"
          >
            <SectionTitle number="05" title="后续任务" />
            <el-tabs
              model-value="purchaseOrder"
              ><el-tab-pane
                :label="`创建采购订单（${purchaseOrderTasks.length}）`"
                name="purchaseOrder"
                ><el-table :data="purchaseOrderTasks" border size="small"
                  ><el-table-column label="任务状态" width="100"><template #default="{ row }"><el-tag :type="contractDownstreamOrderCode(activeContractPage.data) ? 'success' : 'warning'" effect="light" size="small">{{ contractDownstreamOrderCode(activeContractPage.data) ? '已生成' : row.status }}</el-tag></template></el-table-column
                  ><el-table-column label="订单号（执行后才有）" min-width="175"><template #default="{ row }"><el-link v-if="contractDownstreamOrderCode(activeContractPage.data)" type="primary" :underline="false" @click="openLinkedOrderByContract(activeContractPage.data)">{{ contractDownstreamOrderCode(activeContractPage.data) }}</el-link><span v-else>{{ row.orderCode }}</span></template></el-table-column
                  ><el-table-column
                    prop="spu"
                    label="采购SPU"
                    min-width="170" /><el-table-column
                    prop="skuCode"
                    label="SKU编码"
                    width="160" /><el-table-column
                    prop="sku"
                    label="采购SKU"
                    min-width="220" /><el-table-column
                    prop="price"
                    label="单台采购价"
                    width="115"
                    align="right" /><el-table-column
                    prop="quantity"
                    label="采购数量"
                    width="100"
                    align="right" /><el-table-column
                    prop="warehouse"
                    label="入库仓库"
                    min-width="140" /></el-table></el-tab-pane
            ></el-tabs>
          </article>
          <article
            v-if="activeContractPage.data.type === 'sale' && activeContractPage.data.contractMode !== 'framework'"
            class="section-card contract-readonly-section"
          >
            <SectionTitle number="05" title="后续任务" />
            <div class="sale-order-auto-task is-readonly">
              <strong>销售订单生成</strong>
              <el-switch
                :model-value="activeContractPage.data.autoCreateSaleOrder !== false"
                disabled
              />
            </div>
          </article>
          <article
            v-if="activeContractPage.data.type === 'sale'"
            id="contract-customer-credit"
            class="section-card customer-credit-section"
          >
            <SectionTitle :number="activeContractPage.data.contractMode === 'framework' ? '05' : '06'" title="客户资信信息" />
            <CustomerCreditPanel
              :snapshot="activeContractPage.data.status === '审批中'"
              @inspect="(label) => ElMessage.info(`查看${label}明细`)"
            />
          </article>
          <article
            v-if="activeContractPage.data.status === '已生效' && activeContractChangeRecords.length"
            class="section-card contract-readonly-section"
          >
            <SectionTitle :number="activeContractPage.data.type === 'sale' && activeContractPage.data.contractMode !== 'framework' ? '07' : '06'" title="合同变更记录" />
            <el-collapse v-model="activeContractHistoryRecord" accordion class="contract-change-history-list">
              <el-collapse-item v-for="(record, recordIndex) in activeContractChangeRecords" :key="record.code" :name="record.code">
                <template #title>
                  <div class="contract-change-history-title">
                    <strong>变更记录{{ contractHistoryIndexLabel(recordIndex) }}</strong>
                    <el-tag :type="record.status === '已生效' ? 'success' : 'warning'" size="small">{{ record.status }}</el-tag>
                    <span>{{ record.operator || record.applicant }} · {{ record.operatedAt || record.appliedAt }}</span>
                    <span class="contract-change-history-count">涉及{{ record.changedGoodsCount }}个商品</span>
                  </div>
                </template>
                <div class="contract-change-history-body">
                  <div class="contract-change-history-meta">
                    <div><span>操作时间/操作人</span><strong>{{ record.operatedAt || record.appliedAt }} / {{ record.operator || record.applicant }}</strong></div>
                    <div><span>原合同编号</span><el-link type="primary">{{ record.sourceContractCode }}</el-link></div>
                    <div><span>变更合同编号</span><el-link type="primary" @click="openContractChangeRecord(record)">{{ record.changedContractCode || record.code }}</el-link></div>
                  </div>

                  <section class="contract-change-history-section">
                    <h4>合同信息变化</h4>
                    <el-table :data="record.fieldChanges" border size="small">
                      <el-table-column type="index" label="序号" width="64" />
                      <el-table-column prop="field" label="字段" min-width="190" />
                      <el-table-column prop="before" label="原值" min-width="180" />
                      <el-table-column prop="after" label="调整后的值" min-width="180" />
                      <el-table-column prop="delta" label="变化值" min-width="150">
                        <template #default="{ row }"><span class="contract-change-history-delta">{{ row.delta }}</span></template>
                      </el-table-column>
                    </el-table>
                  </section>

                  <section class="contract-change-history-section">
                    <h4>商品信息变化</h4>
                    <el-table
                      :data="contractHistoryGoodsRows(record)"
                      :span-method="contractHistoryGoodsSpanMethod"
                      :cell-class-name="contractHistoryGoodsCellClassName"
                      border
                      size="small"
                      class="contract-history-goods-table"
                    >
                      <el-table-column label="修改类型" width="92" align="center" fixed="left">
                        <template #default="{ row }"><el-tag type="warning" effect="plain" size="small">{{ row.productChangeType }}</el-tag></template>
                      </el-table-column>
                      <el-table-column prop="valueType" label="对比项" width="72" align="center" fixed="left" />
                      <el-table-column prop="spuName" label="SPU名称" min-width="170" />
                      <el-table-column prop="skuName" label="SKU名称" min-width="220" />
                      <el-table-column prop="specModel" label="配置说明" min-width="160" />
                      <el-table-column prop="firstInboundAt" label="首批入库时间" width="130" />
                      <el-table-column prop="turnover" label="预计周转/月" width="115" align="right" />
                      <el-table-column prop="goodsStatus" label="商品状态" min-width="140" />
                      <el-table-column prop="quantity" :label="activeContractPage.data.type === 'sale' ? '销售数量' : '采购数量'" width="105" align="right" />
                      <el-table-column prop="lastPurchasePrice" label="上次采购单价" width="125" align="right" />
                      <el-table-column prop="purchasePrice" label="单台采购价" width="120" align="right" />
                      <el-table-column prop="salePrice" label="单台销售价" width="120" align="right" />
                      <el-table-column prop="amount" label="合计金额" width="130" align="right" />
                      <el-table-column prop="inventoryQuantity" label="库存数量" width="105" align="right">
                        <template #default="{ row }"><el-link v-if="row.inventoryQuantity" type="primary">{{ row.inventoryQuantity }}</el-link><span v-else>{{ row.inventoryQuantity }}</span></template>
                      </el-table-column>
                    </el-table>
                  </section>
                </div>
              </el-collapse-item>
            </el-collapse>
          </article>
          <article
            v-if="activeContractPage.data.status === '待提交'"
            class="section-card"
          >
            <SectionTitle
              :number="contractApprovalSectionNumber"
              title="审批进度"
            /><el-empty
              description="合同提交后展示审批进度与审批评论"
              :image-size="60"
            />
          </article>
          <article
            v-if="activeContractPage.data.status !== '待提交'"
            id="contract-approval-progress"
            class="section-card"
          >
            <SectionTitle
              :number="contractApprovalSectionNumber"
              title="审批进度"
            />
            <el-table
              :data="approvalProgressRows"
              border
              size="small"
              :row-class-name="approvalProgressRowClass"
              class="approval-progress-table"
            >
              <el-table-column label="节点名称" min-width="260">
                <template #default="{ row }">
                  <div
                    :class="[
                      'approval-event-name',
                      {
                        'is-cc': row.eventType === 'cc',
                        'is-parallel-child': row.parallelChild,
                      },
                    ]"
                  >
                    <el-tag
                      v-if="row.eventType === 'cc'"
                      type="info"
                      size="small"
                      effect="plain"
                      >抄送事件</el-tag
                    >
                    <span v-if="row.parallelChild" class="parallel-branch-line"></span>
                    <strong>{{ row.name }}</strong>
                    <small v-if="row.summary">{{ row.summary }}</small>
                  </div>
                </template>
              </el-table-column>
              <el-table-column label="审批人" min-width="190">
                <template #default="{ row }">
                  <span :class="{ 'cc-recipient': row.eventType === 'cc' }">
                    {{ row.approver || '-' }}
                  </span>
                </template>
              </el-table-column>
              <el-table-column label="审批结果" width="130" align="center">
                <template #default="{ row }">
                  <span v-if="row.group" class="parallel-node-label">{{ row.result }}</span>
                  <span v-else-if="row.eventType === 'cc'" class="cc-event-result">已抄送</span>
                  <el-tag v-else size="small" :type="approvalResultType(row.result)">{{ row.result }}</el-tag>
                </template>
              </el-table-column>
              <el-table-column label="审批意见" min-width="300">
                <template #default="{ row }">
                  <el-tooltip
                    :content="approvalOpinionText(row)"
                    :disabled="approvalOpinionText(row).length <= 28"
                    placement="top-start"
                  >
                    <span
                      :class="[
                        'approval-opinion-text',
                        {
                          empty: !row.opinion || row.opinion === '-',
                          reject: row.result === '已驳回',
                          returned: row.result === '已退回',
                        },
                      ]"
                      >{{ approvalOpinionText(row) }}</span
                    >
                  </el-tooltip>
                </template>
              </el-table-column>
              <el-table-column prop="time" label="审批时间" width="180" />
            </el-table>
          </article>
          <article
            v-if="activeContractPage.data.status !== '待提交'"
            id="contract-approval-comments"
            class="section-card approval-comments-card"
          >
            <SectionTitle
              :number="contractCommentSectionNumber"
              title="审批评论"
            />
            <div class="approval-comment-stream">
              <div
                v-for="comment in approvalComments"
                :key="`${comment.user}-${comment.time}`"
                class="approval-comment-item"
              >
                <div class="comment-avatar">{{ comment.user.slice(0, 1) }}</div>
                <div class="approval-comment-body">
                  <div class="approval-comment-meta">
                    <strong>{{ comment.user }}</strong><span>{{ comment.time }}</span>
                  </div>
                  <p>{{ comment.content }}</p>
                  <div v-if="comment.reply" class="approval-comment-reply">
                    <strong>{{ comment.reply.user }}回复：</strong>{{ comment.reply.content }}
                  </div>
                  <el-button link type="primary">回复</el-button>
                </div>
              </div>
            </div>
            <div
              v-if="activeContractPage.data.status === '审批中'"
              class="approval-comment-editor"
            >
              <el-input
                v-model="approvalDiscussionComment"
                type="textarea"
                :rows="2"
                maxlength="500"
                show-word-limit
                placeholder="补充讨论内容，可@相关人员；此处评论不代表审批结论"
              />
              <el-button
                type="primary"
                :disabled="!approvalDiscussionComment.trim()"
                @click="sendApprovalDiscussionComment"
                >发表评论</el-button
              >
            </div>
          </article>
        </div>
          <footer
            v-if="activeContractPage.data.status === '审批中'"
            :class="['approval-operation-dock', 'compact', { 'is-return-mode': approvalDecision === 'return' }]"
          >
            <div class="approval-compact-fields">
              <span class="approval-compact-label">审批操作</span>
              <el-radio-group v-model="approvalDecision">
                <el-radio value="approve">通过</el-radio>
                <el-radio value="reject">驳回</el-radio>
                <el-radio value="return">退回</el-radio>
              </el-radio-group>
              <el-input
                v-if="approvalDecision !== 'return'"
                v-model="approvalOperationRemark"
                type="textarea"
                :autosize="{ minRows: 1, maxRows: 3 }"
                maxlength="500"
                show-word-limit
                :placeholder="
                  approvalDecision === 'reject'
                    ? '请输入驳回原因（必填）'
                    : approvalDecision === 'return'
                      ? '请输入退回原因（必填）'
                    : '填写审批意见（选填）'
                "
              />
              <el-button
                v-if="approvalDecision !== 'return'"
                type="primary"
                :loading="approvalSubmitting"
                :disabled="approvalSubmitting"
                @click="submitApprovalOperation"
                >提交</el-button
              >
            </div>
            <div v-if="approvalDecision === 'return'" class="approval-return-panel">
              <div class="approval-return-heading">
                <strong><i>*</i>退回节点</strong>
                <span>被勾选人处理后，将按原流程继续审批</span>
              </div>
              <el-table
                :data="approvalReturnNodeRows"
                border
                size="small"
                max-height="160"
              >
                <el-table-column width="48" align="center">
                  <template #default="{ row }">
                    <el-checkbox v-model="row.selected" />
                  </template>
                </el-table-column>
                <el-table-column prop="order" label="序号" width="64" />
                <el-table-column prop="name" label="节点名称" min-width="260" />
                <el-table-column prop="approver" label="审批人/提交人" min-width="180" />
                <el-table-column prop="opinion" label="审批意见" min-width="220" />
              </el-table>
              <div class="approval-return-reason">
                <label><i>*</i>退回原因</label>
                <el-input
                  v-model="approvalOperationRemark"
                  type="textarea"
                  :rows="1"
                  maxlength="500"
                  show-word-limit
                  placeholder="请输入退回原因"
                />
              </div>
              <div class="approval-return-actions">
                <el-button @click="cancelApprovalReturn">取消</el-button>
                <el-button type="primary" :loading="approvalSubmitting" :disabled="approvalSubmitting" @click="submitApprovalOperation">提交</el-button>
              </div>
            </div>
          </footer>
        </div>
        <aside :class="['contract-side-directory', { collapsed: contractWorkbenchCollapsed }]">
          <button class="workbench-boundary-toggle" :title="contractWorkbenchCollapsed ? '展开右侧工作台' : '收起右侧工作台'" @click="contractWorkbenchCollapsed = !contractWorkbenchCollapsed">
            <span>{{ contractWorkbenchCollapsed ? '‹' : '›' }}</span><em v-if="contractWorkbenchCollapsed">{{ activeContractPage.data.type === 'sale' ? (activeContractPage.data.status === '审批中' ? 4 : 3) : (activeContractPage.data.status === '审批中' ? 2 : 1) }}</em>
          </button>
          <div class="contract-side-scroll">
          <section v-show="!contractWorkbenchCollapsed" class="flow-navigation-card">
            <div class="flow-control-toggle"><List /><span>模块导航</span></div>
            <button
              v-for="(item, index) in contractDetailModules"
              :key="item.label"
              :class="[
                'flow-control-item',
                { active: index === currentContractDetailModule },
              ]"
              @click="jumpToContractDetailModule(index)"
            >
              <span>{{ item.order }}</span
              ><b>{{ item.label }}</b
              >
            </button>
          </section>
          <div v-show="!contractWorkbenchCollapsed" class="flow-status-reminders contract-status-reminders">
            <div>
              <b>风险与提醒</b
              ><span>{{
                activeContractPage.data.type === "sale"
                  ? activeContractPage.data.status === "审批中" ? "3项风险 · 1项提醒" : "3项风险"
                  : activeContractPage.data.status === "审批中" ? "2项风险 · 1项提醒" : "2项风险"
              }}</span>
            </div>
            <template v-if="activeContractPage.data.type === 'purchase'">
              <button class="risk-item risk-critical" @click="openSupplierDetail(activeContractPage.data.enterprise, 'supplier')"><span>供应商状态</span><strong class="risk-status-tag">黑名单</strong></button>
              <button class="risk-item risk-critical" @click="ElMessage.info('查看供应商已付款超期未入库明细')"><span>已付款超期未入库金额</span><strong class="risk-value">¥120,000.00</strong></button>
            </template><template v-else>
              <button class="risk-item risk-critical" @click="ElMessage.info('查看客户超期应收明细')"><span>客户存在超期应收</span><strong class="risk-value">¥249,836.00</strong></button>
              <button class="risk-item risk-critical" @click="ElMessage.info('查看客户额度占用明细')"><span>当前可用额度为负</span><strong class="risk-value">¥524,692.00</strong></button>
              <button class="risk-item risk-critical" @click="ElMessage.info('查看客户超期明细')"><span>当前最长超期</span><strong class="risk-value">34 天</strong></button>
            </template><button v-if="activeContractPage.data.status === '审批中'" class="risk-item risk-normal"><span>AI识别结果及印章配置待核对</span><strong class="reminder-status-tag">待核对</strong></button>
          </div></div>
        </aside>
      </section>

      <section
        v-else-if="activeView !== 'contract' && !activeOrderPage"
        :class="[
          'document-page',
          {
            'budget-create-page': isEditing,
            'budget-edit-page': mode === 'edit',
            'budget-readonly-page': !isEditing,
            'budget-detail-view': mode === 'detail',
            'budget-approval-view': mode === 'audit',
            'budget-flow-template': prototypeVariant === 'flow-template',
          },
        ]"
      >
        <header :class="['document-header', { 'contract-detail-summary-header budget-unified-summary': !isEditing }]">
          <div class="title-block">
            <div v-if="!isEditing" class="eyebrow">{{ businessTypeDisplay(documentData.type) }}</div>
            <div v-else class="eyebrow">{{ modeLabel }} · {{ businessTypeDisplay(documentData.type) }}</div>
            <h1>{{ documentTitle }} <el-tag v-if="!isEditing" :type="mode === 'audit' ? 'warning' : 'success'">{{ mode === 'audit' ? '审批中' : '审批完成' }}</el-tag></h1>
            <p v-if="!isEditing" class="document-meta">
              <span>预算单编号：{{ documentData.code }}</span>
              <span>{{ isSalesBudgetType ? '客户' : '供应商' }}：<el-link type="primary" @click="openSupplierDetail(isSalesBudgetType ? form.dynamic.customer : form.supplier, isSalesBudgetType ? 'customer' : 'supplier')">{{ (isSalesBudgetType ? form.dynamic.customer : form.supplier) || '—' }}</el-link></span>
              <span>{{ isSalesBudgetType ? '销售责任人' : '采购责任人' }}：{{ (isSalesBudgetType ? form.dynamic.salesOwner : form.owner) || '—' }}</span>
              <span>制单时间：{{ documentData.created || '—' }}</span>
              <span>最后更新：{{ documentData.updated || documentData.created || '—' }}</span>
            </p>
          </div>
          <div v-if="!isEditing" class="contract-detail-header-metrics budget-summary-metrics">
            <div v-for="metric in budgetSummaryMetrics" :key="metric.label"><span>{{ metric.label }}</span><strong :class="{ 'margin-rate-abnormal': metric.warning }">{{ metric.value }}</strong><small v-if="metric.warning" class="margin-warning-tag">低于15%</small></div>
            <div><span>低流速商品</span><el-tooltip content="按低流速标记统计SKU种类，同一SKU多行只计1种"><strong :class="['slow-sku-count', { 'slow-sku-warning': slowSkuCount > 0 }]">{{ slowSkuCount }}<small>种</small></strong></el-tooltip></div>
          </div>
        </header>

        <div class="document-layout">
          <div class="approval-page-main">
          <div
            ref="scrollArea"
            class="document-scroll"
            @scroll="updateBudgetCurrentModule"
          >
            <article id="basic" class="section-card">
              <SectionTitle :number="isEditing ? '1' : '01'" title="基础信息" />
              <el-form
                :model="form"
                label-position="top"
                :disabled="!isEditing"
              >
<el-row :gutter="20" class="budget-business-source-row">
                  <el-col :span="6"
                    ><el-form-item label="业务类型" required
                      ><el-cascader
                        v-if="isEditing"
                        v-model="budgetBusinessPath"
                        :disabled="mode === 'edit'"
                        :options="businessTypeCascaderOptions"
                        :props="{ expandTrigger: 'hover' }"
                        separator=" / "
                        :show-all-levels="true"
                        @change="handleBudgetBusinessPathChange" />
                      <div v-else class="detail-result business-type-result">
                        <strong>{{ businessTypeDisplay(form.type) }}</strong>
                      </div></el-form-item
                  ></el-col>
                  <el-col
                      v-for="field in basicTypeFields"
                      :key="field.key"
                      :span="6"
                    >
                      <el-form-item
                        :label="field.label"
                        :required="field.required"
                      >
                        <el-link v-if="!isEditing && field.key === 'customer'" type="primary" @click="openSupplierDetail(form.dynamic[field.key], 'customer')">{{ form.dynamic[field.key] || '—' }}</el-link>
                        <div v-else-if="field.kind === 'select'" :class="['entity-select-with-risk', { 'has-risk': field.key === 'customer' && form.dynamic[field.key] }]">
                          <el-tooltip v-if="field.key === 'customer' && form.dynamic[field.key]" content="该客户在黑名单中" placement="top"><span class="entity-risk-icon">!</span></el-tooltip>
                          <el-select
                          v-model="form.dynamic[field.key]" :disabled="budgetFieldLocked(field.key)"
                          :placeholder="`请选择${field.label}`"
                          ><el-option
                            v-for="option in field.options"
                            :key="option"
                            :label="option"
                            :value="option"
                        /></el-select></div>
                        <el-input
                          v-else-if="field.kind === 'number' && isDayField(field.key)"
                          :model-value="String(form.dynamic[field.key] ?? '')"
                          :disabled="budgetFieldLocked(field.key)"
                          inputmode="numeric"
                          maxlength="4"
                          placeholder="请输入整数"
                          @input="setDynamicDayValue(field.key, $event)"
                          ><template #suffix>天</template></el-input
                        >
                        <el-input-number
                          v-else-if="field.kind === 'number'"
                          v-model="form.dynamic[field.key]" :disabled="budgetFieldLocked(field.key)"
                          :min="0"
                        />
                        <el-switch
                          v-else-if="field.kind === 'switch'"
                          v-model="form.dynamic[field.key]" :disabled="budgetFieldLocked(field.key)"
                          inline-prompt
                          active-text="是"
                          inactive-text="否"
                        />
                        <el-input
                          v-else
                          v-model="form.dynamic[field.key]" :disabled="budgetFieldLocked(field.key)"
                          :placeholder="`请输入${field.label}`"
                        />
                      </el-form-item>
                    </el-col>
                  <el-col :span="6"
                    ><el-form-item label="合同签署主体" required
                      ><el-select v-model="form.entity" :disabled="budgetFieldLocked('outEnterpriseId')"
                        ><el-option
                          label="四川科瑞供应链管理有限公司"
                          value="四川科瑞供应链管理有限公司" /></el-select></el-form-item
                  ></el-col>
                  <el-col :span="6" class="budget-valid-days-field"
                     ><el-form-item
                      :label="isEditing ? '预算有效期（天）' : '预算有效期'"
                      required
                      ><el-input
                        v-if="isEditing"
                        :model-value="String(form.validDays ?? '')" :disabled="budgetFieldLocked('budgeLifecycle')"
                        inputmode="numeric"
                        maxlength="4"
                        placeholder="请输入整数"
                        @input="setBudgetDayValue('validDays', $event, 1)"
                        ><template #suffix>天</template></el-input
                      >
                      <div v-else class="detail-result">
                        <strong>{{ form.validDays || "—" }}</strong
                        ><span v-if="form.validDays">天</span>
                      </div>
                      <div v-if="isEditing" class="field-tip">
                        <InfoFilled />提示：需要在预算审批通过后{{
                          form.validDays
                        }}天内完成销售、采购订单的创建
                      </div></el-form-item
                    ></el-col
                   >
                  <template v-if="isSalesBudgetType">
                    <el-col :span="6"><el-form-item label="客户" required><el-input v-if="isEditing" v-model="form.dynamic.customer" :disabled="budgetFieldLocked('salePurchaseEnterpriseId')" placeholder="请选择客户" /><el-link v-else type="primary" @click="openSupplierDetail(form.dynamic.customer || '成都启航科技有限公司', 'customer')">{{ form.dynamic.customer || '成都启航科技有限公司' }}</el-link></el-form-item></el-col>
                    <el-col :span="6"><el-form-item label="销售责任人" required><el-select v-if="isEditing" v-model="form.dynamic.salesOwner" :disabled="budgetFieldLocked('saleResponsiblePeople')"><el-option label="王芳" value="王芳" /><el-option label="周敏" value="周敏" /></el-select><el-link v-else type="primary" @click="openOwnerDetail(form.dynamic.salesOwner || '王芳')">{{ form.dynamic.salesOwner || '王芳' }}</el-link></el-form-item></el-col>
                  </template>
                  <el-col :span="6"
                    ><el-form-item label="供应商" required
                      ><div v-if="isEditing" :class="['entity-select-with-risk', { 'has-risk': form.supplier }]">
                        <el-tooltip v-if="form.supplier" content="该供应商在黑名单中" placement="top"><span class="entity-risk-icon">!</span></el-tooltip>
                        <el-select v-model="form.supplier" :disabled="budgetFieldLocked('supplier')"
                        ><el-option
                          label="成都星海科技有限公司"
                          value="成都星海科技有限公司" /><el-option label="大联想伙伴网" value="大联想伙伴网" /><el-option label="追觅" value="追觅" /><el-option label="翰林汇" value="翰林汇" /></el-select></div
                      ><el-link
                        v-else
                        class="detail-entity-link" @click="openSupplierDetail(form.supplier)"
                        type="primary"
                        >{{ form.supplier || "—" }}</el-link
                      ></el-form-item
                  ></el-col>
                  <el-col v-if="isStockBudgetType" :span="6"
                    ><el-form-item label="采购责任人" required
                      ><el-select v-model="form.owner" :disabled="budgetFieldLocked('purchaseResponsiblePeople')"
                        ><el-option
                          label="张晨"
                          value="张晨" /></el-select></el-form-item
                  ></el-col>
                  <el-col v-if="mode === 'edit'" :span="8"
                    ><el-form-item label="预算单编号"
                      ><el-input
                        :model-value="documentData.code"
                        disabled /></el-form-item
                  ></el-col>
                  <el-col v-if="form.supplier && businessUnitField" :span="6"
                    ><el-form-item label="业务单元" required
                      ><el-select
                        v-model="form.dynamic.businessUnit" :disabled="budgetFieldLocked('businessLine')"
                        placeholder="请选择业务单元"
                        ><el-option
                          v-for="option in businessUnitField.options"
                          :key="option"
                          :label="option"
                          :value="option" /></el-select></el-form-item
                  ></el-col>
                  <el-col v-if="form.supplier" :span="6" class="budget-business-tags-field"><el-form-item label="业务标签"><el-select v-if="isEditing" v-model="form.businessTags" :disabled="budgetFieldLocked('businessTag')" multiple tag-type="primary" class="business-tag-select"><el-option label="重点业务" value="重点业务" /><el-option label="项目业务" value="项目业务" /><el-option label="渠道业务" value="渠道业务" /></el-select><div v-else class="business-tag-list"><el-tag v-for="tag in form.businessTags" :key="tag" type="primary" size="small" effect="light">{{ tag }}</el-tag></div></el-form-item></el-col>
                </el-row>
                <el-row v-if="isRobotOrderSupplier" :gutter="20">
                  <el-col :span="8"><el-form-item label="是否由机器人下单"><div v-if="!isEditing" class="detail-result"><strong>{{ form.dynamic.robotOrder ? '是' : '否' }}</strong></div><el-switch v-else v-model="form.dynamic.robotOrder" :disabled="budgetFieldLocked('robotOrder')" inline-prompt active-text="是" inactive-text="否" /><div class="robot-order-trigger-tip">仅支持已接入机器人下单的供应商；当前供应商：{{ form.supplier }}</div></el-form-item></el-col>
                </el-row>
                <section v-if="budgetRobotFields.length" class="supplier-robot-panel">
                  <div class="supplier-robot-panel__header"><div><strong>机器人下单信息（{{ form.supplier }}）</strong><span>以下字段仅适用于当前供应商</span></div><el-tag type="primary" size="small" effect="plain">供应商专属</el-tag></div>
                  <el-row :gutter="20" class="robot-order-fields">
                    <el-col v-for="fieldLabel in budgetRobotFields" :key="fieldLabel" :span="8">
                      <el-form-item :label="fieldLabel"><el-input v-model="form.dynamic[`robot_${fieldLabel}`]" :disabled="fieldLabel === 'SEC业务'" :placeholder="`请输入${fieldLabel}`" /></el-form-item>
                    </el-col>
                  </el-row>
                </section>
              </el-form>
            </article>

            <article id="plan" class="section-card">
              <SectionTitle
                :number="isEditing ? '2' : '02'"
                title="预算计划 / 收益测算"
              />
              <div class="split-panel">
                <div class="plan-form">
                  <h3>计划信息</h3>
                  <el-form
                    :model="form"
                    label-position="top"
                    :disabled="!isEditing"
                  >
                    <el-row :gutter="16">
                      <el-col :span="12"
                        ><el-form-item label="预计到货日期" required
                          ><el-date-picker
                            v-if="isEditing"
                            v-model="form.arrival"
                            type="date"
                            value-format="YYYY-MM-DD"
                          />
                          <div v-else class="detail-result detail-date">
                            <span class="detail-date-mark">日</span
                            ><strong>{{ form.arrival || "—" }}</strong>
                          </div></el-form-item
                        ></el-col
                      >
                      <el-col v-if="isStockBudgetType" :span="12"
                        ><el-form-item label="预计付款日期" required
                          ><el-date-picker
                            v-if="isEditing"
                            v-model="form.payment" :disabled="budgetFieldLocked('estimatedPaymentDate')"
                            type="date"
                            value-format="YYYY-MM-DD"
                          />
                          <div v-else class="detail-result detail-date">
                            <span class="detail-date-mark">日</span
                            ><strong>{{ form.payment || "—" }}</strong>
                          </div></el-form-item
                        ></el-col
                      >
                      <el-col v-if="isSalesBudgetType" :span="12"><el-form-item :label="isEditing ? '销售账期（天）' : '销售账期'" required><el-input v-if="isEditing" :model-value="String(form.salesDays ?? '')" :disabled="budgetFieldLocked('saleBillTime')" inputmode="numeric" maxlength="4" placeholder="请输入整数" @input="setBudgetDayValue('salesDays', $event, 0)"><template #suffix>天</template></el-input><div v-else class="detail-result detail-term-result"><strong>{{ form.salesDays ?? '—' }}</strong><span v-if="form.salesDays !== null && form.salesDays !== undefined">天</span></div></el-form-item></el-col>
                      <el-col :span="12"
                        ><el-form-item
                          :label="isEditing ? '采购账期（天）' : '采购账期'"
                          required
                          ><el-input
                            v-if="isEditing"
                            :model-value="String(form.purchaseDays ?? '')" :disabled="budgetFieldLocked('billTime')"
                            inputmode="numeric"
                            maxlength="4"
                            placeholder="请输入整数"
                            @input="setBudgetDayValue('purchaseDays', $event, 0)"
                            ><template #suffix>天</template></el-input
                          >
                          <div v-else class="detail-result detail-term-result">
                            <strong>{{ form.purchaseDays ?? "—" }}</strong
                            ><span
                              v-if="
                                form.purchaseDays !== null &&
                                form.purchaseDays !== undefined
                              "
                              >天</span
                            >
                          </div></el-form-item
                        ></el-col
                      >
                      <el-col v-if="isStockBudgetType" :span="12"
                        ><el-form-item
                          :label="isEditing ? '最长销售周期（天）' : '最长销售周期'"
                          ><div class="detail-result">
                            <strong>{{ budgetMaxSaleCycle }}</strong
                            ><span>天</span>
                          </div></el-form-item
                        ></el-col
                      >
                      <el-col v-if="isStockBudgetType" :span="12"
                        ><el-form-item label="市场环境说明" required
                          ><el-select v-model="form.dynamic.marketEnvironment" :disabled="budgetFieldLocked('marketAnalysisId')"
                            ><el-option
                              v-for="option in [
                                '价格稳定',
                                '价格上涨',
                                '价格下行',
                                '其他',
                              ]"
                              :key="option"
                              :label="option"
                              :value="option" /></el-select></el-form-item
                      ></el-col>
                      <el-col :span="12"
                        ><el-form-item :label="isEditing ? '项目单毛利回补总额' : '预计项目单毛利回补总额'"
                          ><el-input-number
                            v-if="isEditing"
                            v-model="form.dynamic.profitBackfill" :disabled="budgetFieldLocked('profitAdd')"
                            :min="0"
                          />
                          <div v-else class="detail-result detail-money">
                            <strong
                              >¥{{
                                Number(
                                  form.dynamic.profitBackfill || 0,
                                ).toLocaleString("zh-CN", {
                                  minimumFractionDigits: 2,
                                  maximumFractionDigits: 2,
                                })
                              }}</strong
                            >
                          </div></el-form-item
                        ></el-col
                      >
                      <el-col v-if="form.dynamic.marketEnvironment === '其他'" :span="24"><el-form-item label="其他说明"><el-input v-model="form.otherDescription" type="textarea" :rows="2" maxlength="200" show-word-limit /></el-form-item></el-col>
                      <el-col :span="24"
                        ><el-form-item label="利润说明" :required="budgetProfitDescriptionRequired" :error="budgetProfitDescriptionError"
                          ><el-input
                            v-model="form.profitDesc"
                            type="textarea"
                            :rows="3"
                            maxlength="500"
                            show-word-limit
                            :placeholder="budgetProfitDescriptionRequired ? '当前毛利率小于0或大于100%，请填写利润说明' : '请输入利润说明（选填）'" /></el-form-item
                      ></el-col>
                    </el-row>
                  </el-form>
                <h3 class="budget-subsection-title budget-support-title">附件</h3>
                <div class="attachment-layout budget-basic-support">
                  <div class="attachment-column">
                    <el-upload
                      v-if="isEditing"
                      class="inline-attachment-upload"
                      :disabled="budgetFieldLocked('file')"
                      action="#"
                      :auto-upload="false"
                      multiple
                      :limit="5"
                      :on-change="handleAttachmentChange"
                      accept=".jpg,.jpeg,.png,.pdf,.xls,.xlsx"
                    >
                      <div class="inline-upload-row"><span class="inline-upload-action"><Upload /><b>上传附件</b></span><span class="inline-upload-help">支持 .jpg、.png、.pdf、.xls、.xlsx 等，单个文件不超过20MB</span></div>
                    </el-upload>
                    <div v-else class="budget-file-list">
                      <div v-for="file in budgetAttachmentExamples.slice(0, attachmentsExpanded ? budgetAttachmentExamples.length : 2)" :key="file.name" class="file-row">
                        <Document />
                        <div><b :title="file.name">{{ file.name }}</b><span>{{ file.size }} · 李然上传 · 演示附件</span></div>
                        <el-button link type="primary" @click="ElMessage.info('演示附件，尚未接入真实文件预览')">预览</el-button>
                        <el-button link @click="ElMessage.info('演示附件，暂无真实文件可下载')">下载</el-button>
                      </div>
                      <el-button v-if="budgetAttachmentExamples.length > 2" class="budget-plan-attachment-more" link type="primary" @click="attachmentsExpanded = !attachmentsExpanded">{{ attachmentsExpanded ? '收起附件' : `查看全部（${budgetAttachmentExamples.length}）` }}<ArrowDown :class="{ rotated: attachmentsExpanded }" /></el-button>
                    </div>
                  </div>
                </div>
                </div>
                <div class="metrics">
                  <h3>收益测算 <small>根据商品明细自动计算</small></h3>
                  <div class="metric-grid">
                    <div
                      v-for="metric in metrics"
                      :key="metric.label"
                      :class="{ warning: metric.warning }"
                    >
                      <span class="metric-label"
                        >{{ metric.label
                        }}<el-tooltip :content="metric.rule" placement="top" popper-class="metric-rule-tooltip"
                          ><QuestionFilled /></el-tooltip></span
                      ><strong>{{ metric.value }}</strong>
                    </div>
                  </div>
                </div>
              </div>
            </article>

            <article id="goods" class="section-card wide-card">
              <SectionTitle :number="isEditing ? '3' : '03'" title="采销明细">
                <template v-if="isEditing && canEditBudgetGoodsStructure">
                  <div
                    class="goods-actions"
                    style="
                      display: inline-flex;
                      flex-direction: row;
                      flex-wrap: nowrap;
                      align-items: center;
                      gap: 8px;
                      width: auto;
                      white-space: nowrap;
                    "
                  >
                    <el-button
                      type="primary"
                      :icon="Plus"
                      @click="openProductDialog"
                      >添加商品</el-button
                    >
                    <el-upload
                      style="display: inline-flex; width: auto; flex: none"
                      action="#"
                      :auto-upload="false"
                      :show-file-list="false"
                      accept=".xls,.xlsx"
                      :on-change="handleBatchImport"
                    >
                      <el-button :icon="Upload">导入商品</el-button>
                    </el-upload>
                  </div>
                </template>
              </SectionTitle>
              <GoodsDetailTabs ref="budgetGoodsTabs" main-label="采销明细">
              <el-table :data="isEditing ? goods : visibleBudgetGoods" border>
                <el-table-column v-if="isEditing && canEditBudgetGoodsStructure" type="selection" width="50" />
                <el-table-column type="index" label="序号" width="58" fixed="left" />
                <el-table-column label="商品信息" min-width="420" fixed="left">
                  <template #default="{ row }">
                    <div class="order-goods-product-stack">
                      <div><small>SPU名称</small><el-tag v-if="isLowFlowGoods(row)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag><b>{{ row.spuName }}</b></div>
                      <div><small>SKU名称</small><span>{{ row.skuName }}</span></div>
                      <div><small>SKU编码</small><span>{{ row.skuCode || '—' }}</span></div>
                    </div>
                  </template>
                </el-table-column>
                <el-table-column prop="businessUnit" min-width="145" show-overflow-tooltip>
                  <template #header><span v-if="budgetGoodsRequireBusinessUnit" class="required-column">*</span>业务单元</template>
                </el-table-column>
                <el-table-column :label="budgetGoodsUsesExternal ? '外采数量' : '采购数量'" width="145"
                  ><template #default="{ row }"
                    ><div class="goods-quantity-action"><el-input-number
                      v-if="isEditing"
                      v-model="row.purchaseQuantity" :disabled="budgetGoodsFieldLocked(row, 'purchaseQuantity')"
                      :min="0"
                      controls-position="right"
                    /><span v-else>{{ row.purchaseQuantity }}</span></div></template
                  ></el-table-column
                >
                <el-table-column v-if="budgetGoodsShowCurrentStock" label="当前商品库存量" width="135" align="right"
                  ><template #default="{ row }"
                    ><el-link type="primary" @click="budgetGoodsTabs?.openInventory(row)"
                      >{{ row.stock }}</el-link
                    ></template></el-table-column
                >
                <el-table-column prop="lastPurchasePrice" label="上次采购单价" width="130" align="right"><template #default="{ row }">¥{{ Number(row.lastPurchasePrice || 0).toLocaleString() }}</template></el-table-column>
                <el-table-column :label="budgetGoodsUsesExternal ? '单台外采价格（元）' : '单台采购价（元）'" width="160"
                  ><template #default="{ row }"
                    ><el-input-number
                      v-if="isEditing"
                      v-model="row.purchaseAmount" :disabled="budgetGoodsFieldLocked(row, 'purchaseAmount')"
                      :min="0"
                      :precision="2"
                      controls-position="right"
                    /><span v-else
                      >¥{{ row.purchaseAmount.toLocaleString() }}</span
                    ></template
                  ></el-table-column
                >
                <el-table-column v-if="budgetGoodsUsesExternal" label="使用库存商品数量" width="150"
                  ><template #default="{ row }"><el-input-number v-if="isEditing" v-model="row.numberStockUsed" :disabled="budgetGoodsFieldLocked(row, 'numberStockUsed')" :min="0" controls-position="right" /><span v-else>{{ row.numberStockUsed }}</span></template></el-table-column
                >
                <el-table-column v-if="budgetGoodsUsesExternal" width="185" align="right">
                  <template #header>库存商品单台成本价（元）<el-tooltip content="请联系产品经理给出" placement="top"><QuestionFilled class="column-help-icon" /></el-tooltip></template>
                  <template #default="{ row }"><span>¥{{ Number(row.inPriceStockUsed || 0).toLocaleString() }}</span></template>
                </el-table-column>
                <el-table-column label="单台销售价（元）" width="145"
                  ><template #default="{ row }"
                    ><el-input-number
                      v-if="isEditing"
                      v-model="row.salePrice" :disabled="budgetGoodsFieldLocked(row, 'salePrice')"
                      :min="0"
                      :precision="2"
                      controls-position="right"
                    /><span v-else
                      >¥{{ row.salePrice.toLocaleString() }}</span
                    ></template
                  ></el-table-column
                >
                <el-table-column v-if="budgetGoodsShowSaleCycle" label="预计销售周期（天）" width="150"
                  ><template #default="{ row }"
                    ><el-input-number
                      v-if="isEditing"
                      v-model="row.saleCycle" :disabled="budgetGoodsFieldLocked(row, 'saleCycle')"
                      :min="0"
                      controls-position="right"
                    /><span v-else>{{ row.saleCycle }}</span></template
                  ></el-table-column
                >
                <el-table-column :label="budgetGoodsUsesExternal ? '外采商品预提单台价保（元）' : '预提单台价保（元）'" width="190">
                  <template #default="{ row }"><el-input-number v-if="isEditing" v-model="row.safeAmount" :disabled="budgetGoodsFieldLocked(row, 'safeAmount')" :min="0" :precision="2" controls-position="right" /><span v-else>¥{{ Number(row.safeAmount || 0).toLocaleString() }}</span></template>
                </el-table-column>
                <el-table-column width="155">
                  <template #header><span v-if="budgetGoodsRequirePriceDate" class="required-column">*</span>{{ budgetGoodsPriceDateLabel }}</template>
                  <template #default="{ row }"><el-date-picker v-if="isEditing" v-model="row.priceProtectionDate" :disabled="budgetGoodsFieldLocked(row, 'priceProtectionDate')" type="date" value-format="YYYY-MM-DD" /><span v-else>{{ row.priceProtectionDate || '—' }}</span></template>
                </el-table-column>
                <el-table-column :label="budgetGoodsUsesExternal ? '外采商品预提单台奖励（元）' : '预提单台奖励（元）'" width="195">
                  <template #header><span v-if="budgetGoodsRequireReward" class="required-column">*</span>{{ budgetGoodsUsesExternal ? '外采商品预提单台奖励（元）' : '预提单台奖励（元）' }}</template>
                  <template #default="{ row }"><el-input-number v-if="isEditing" v-model="row.rewardAmount" :disabled="budgetGoodsFieldLocked(row, 'rewardAmount')" :min="0" :precision="2" controls-position="right" /><span v-else>¥{{ Number(row.rewardAmount || 0).toLocaleString() }}</span></template>
                </el-table-column>
                <el-table-column v-if="budgetGoodsShowRewardDate" width="155">
                  <template #header><span v-if="budgetGoodsRequireRewardDate" class="required-column">*</span>预提奖励到账日期</template>
                  <template #default="{ row }"><el-date-picker v-if="isEditing" v-model="row.rewardDate" :disabled="budgetGoodsFieldLocked(row, 'rewardDate')" type="date" value-format="YYYY-MM-DD" /><span v-else>{{ row.rewardDate || '—' }}</span></template>
                </el-table-column>
                <el-table-column
                  v-if="isEditing && canEditBudgetGoodsStructure"
                  label="操作"
                  width="90"
                  fixed="right"
                  ><template #default="{ $index }"
                    ><el-button type="danger" link @click="removeGoods($index)"
                      >删除</el-button
                    ></template
                  ></el-table-column
                >
                <el-table-column v-if="!isEditing" label="备注" min-width="180"><template #default="{ row }">{{ row.remark || '—' }}</template></el-table-column>
              </el-table>
              <div v-if="!isEditing && goods.length > budgetGoodsDefaultVisibleCount" class="order-goods-display-toggle">
                <el-button link type="primary" @click="budgetGoodsExpanded = !budgetGoodsExpanded">
                  {{ budgetGoodsExpanded ? '收起' : `展开全部（共${goods.length}项，另有${goods.length - budgetGoodsDefaultVisibleCount}项）` }}
                </el-button>
                <span>当前展示前 {{ budgetGoodsExpanded ? goods.length : budgetGoodsDefaultVisibleCount }} 项</span>
              </div>
              <div class="goods-table-summary">
                <span>SKU种类：{{ goods.length }}</span>
                <span>合计数量：{{ goodsTotalQuantity }}</span>
                <span>预计采购成本：{{ formatContractMoney(budgetGoodsPurchaseTotal) }}</span>
                <span>预计销售收入：{{ formatContractMoney(budgetGoodsSalesTotal) }}</span>
              </div>
              </GoodsDetailTabs>
            </article>

            <article v-if="mode === 'detail'" id="related" class="section-card">
              <SectionTitle number="04" title="关联单据" />
              <el-tabs v-model="relatedTab"
                ><el-tab-pane label="销售订单（2）" name="sale"
                  ><RelatedTable type="销售订单" /></el-tab-pane
                ><el-tab-pane label="采购订单（1）" name="purchase"
                  ><RelatedTable type="采购订单" /></el-tab-pane
              ></el-tabs>
            </article>

            <el-alert v-if="mode === 'audit'" title="供应商是总代且允许预付款" type="warning" :closable="false" show-icon />
            <article
              v-if="mode === 'audit' || mode === 'detail'"
              id="approval-progress"
              class="section-card"
            >
              <SectionTitle
                :number="mode === 'detail' ? '05' : '04'"
                title="审批进度"
              />
              <el-table
                :data="approvalProgressRows"
                border
                size="small"
                :row-class-name="approvalProgressRowClass"
                class="approval-progress-table"
              >
                <el-table-column label="节点名称" min-width="260">
                  <template #default="{ row }">
                    <div
                      :class="[
                        'approval-event-name',
                        {
                          'is-cc': row.eventType === 'cc',
                          'is-parallel-child': row.parallelChild,
                        },
                      ]"
                    >
                      <el-tag
                        v-if="row.eventType === 'cc'"
                        type="info"
                        size="small"
                        effect="plain"
                        >抄送事件</el-tag
                      >
                      <span v-if="row.parallelChild" class="parallel-branch-line"></span>
                      <strong>{{ row.name }}</strong>
                      <small v-if="row.summary">{{ row.summary }}</small>
                    </div>
                  </template>
                </el-table-column>
                <el-table-column label="审批人" min-width="190">
                  <template #default="{ row }">
                    <span :class="{ 'cc-recipient': row.eventType === 'cc' }">
                      {{ row.approver || '-' }}
                    </span>
                  </template>
                </el-table-column>
                <el-table-column label="审批结果" width="130" align="center">
                  <template #default="{ row }">
                    <span v-if="row.group" class="parallel-node-label">{{ row.result }}</span>
                    <span v-else-if="row.eventType === 'cc'" class="cc-event-result">已抄送</span>
                    <el-tag v-else size="small" :type="approvalResultType(row.result)">{{ row.result }}</el-tag>
                  </template>
                </el-table-column>
                <el-table-column label="审批意见" min-width="300">
                  <template #default="{ row }">
                    <el-tooltip
                      :content="approvalOpinionText(row)"
                      :disabled="approvalOpinionText(row).length <= 28"
                      placement="top-start"
                    >
                      <span
                        :class="[
                          'approval-opinion-text',
                          {
                            empty: !row.opinion || row.opinion === '-',
                            reject: row.result === '已驳回',
                            returned: row.result === '已退回',
                          },
                        ]"
                        >{{ approvalOpinionText(row) }}</span
                      >
                    </el-tooltip>
                  </template>
                </el-table-column>
                <el-table-column prop="time" label="审批时间" width="180" />
              </el-table>
            </article>

            <article
              v-if="mode === 'audit' || mode === 'detail'"
              id="approval-comments"
              class="section-card approval-comments-card"
            >
              <SectionTitle
                :number="mode === 'detail' ? '06' : '05'"
                title="审批评论"
              />
              <div class="approval-comment-stream">
                <div
                  v-for="comment in approvalComments"
                  :key="`${comment.user}-${comment.time}`"
                  class="approval-comment-item"
                >
                  <div class="comment-avatar">{{ comment.user.slice(0, 1) }}</div>
                  <div class="approval-comment-body">
                    <div class="approval-comment-meta">
                      <strong>{{ comment.user }}</strong>
                      <span>{{ comment.time }}</span>
                    </div>
                    <p>{{ comment.content }}</p>
                    <div v-if="comment.reply" class="approval-comment-reply">
                      <strong>{{ comment.reply.user }}回复：</strong>{{ comment.reply.content }}
                    </div>
                    <el-button v-if="mode === 'audit'" link type="primary">回复</el-button>
                  </div>
                </div>
              </div>
              <div v-if="mode === 'audit'" class="approval-comment-editor">
                <el-input
                  v-model="approvalDiscussionComment"
                  type="textarea"
                  :rows="2"
                  maxlength="500"
                  show-word-limit
                  placeholder="补充讨论内容，可@相关人员；此处评论不代表审批结论"
                />
                <el-button
                  type="primary"
                  :disabled="!approvalDiscussionComment.trim()"
                  @click="sendApprovalDiscussionComment"
                  >发表评论</el-button
                >
              </div>
            </article>
          </div>

            <footer v-if="isEditing" class="bottom-actions">
              <el-button v-if="isEditing" @click="requestClose(activeTab)"
                >取消</el-button
              >
              <template v-if="mode === 'edit'">
                <el-button type="primary" @click="openBudgetChangePreview"
                  >保存并提交</el-button
                >
              </template>
              <template v-else>
                <el-button @click="saveDraft">保存草稿</el-button>
                <el-button type="primary" @click="submitDocument"
                  >提交审批</el-button
                >
              </template>
            </footer>
            <footer
              v-if="mode === 'audit'"
              :class="['approval-operation-dock', 'compact', { 'is-return-mode': approvalDecision === 'return' }]"
            >
              <div class="approval-compact-fields">
                <span class="approval-compact-label">审批操作</span>
                <el-radio-group v-model="approvalDecision">
                  <el-radio value="approve">通过</el-radio>
                  <el-radio value="reject">驳回</el-radio>
                  <el-radio value="return">退回</el-radio>
                </el-radio-group>
              <el-input
                v-if="approvalDecision !== 'return'"
                v-model="approvalOperationRemark"
                  type="textarea"
                  :autosize="{ minRows: 1, maxRows: 3 }"
                  maxlength="500"
                  show-word-limit
                  :placeholder="
                    approvalDecision === 'reject'
                      ? '请输入驳回原因（必填）'
                      : approvalDecision === 'return'
                        ? '请输入退回原因（必填）'
                      : '填写审批意见（选填）'
                  "
                />
              <el-button
                v-if="approvalDecision !== 'return'"
                type="primary"
                :loading="approvalSubmitting"
                :disabled="approvalSubmitting"
                @click="submitApprovalOperation"
                  >提交</el-button
                >
              </div>
            <div v-if="approvalDecision === 'return'" class="approval-return-panel">
              <div class="approval-return-heading">
                <strong><i>*</i>退回节点</strong>
                <span>被勾选人处理后，将按原流程继续审批</span>
              </div>
              <el-table
                :data="approvalReturnNodeRows"
                border
                size="small"
                max-height="160"
              >
                <el-table-column width="48" align="center">
                  <template #default="{ row }">
                    <el-checkbox v-model="row.selected" />
                  </template>
                </el-table-column>
                <el-table-column prop="order" label="序号" width="64" />
                <el-table-column prop="name" label="节点名称" min-width="260" />
                <el-table-column prop="approver" label="审批人/提交人" min-width="180" />
                <el-table-column prop="opinion" label="审批意见" min-width="220" />
              </el-table>
              <div class="approval-return-reason">
                <label><i>*</i>退回原因</label>
                <el-input
                  v-model="approvalOperationRemark"
                  type="textarea"
                  :rows="1"
                  maxlength="500"
                  show-word-limit
                  placeholder="请输入退回原因"
                />
              </div>
              <div class="approval-return-actions">
                <el-button @click="cancelApprovalReturn">取消</el-button>
                <el-button type="primary" :loading="approvalSubmitting" :disabled="approvalSubmitting" @click="submitApprovalOperation">提交</el-button>
              </div>
            </div>
            </footer>
          </div>
          <aside
            :class="[
              'flow-module-control',
              { collapsed: flowControlCollapsed },
            ]"
          >
            <button
              class="workbench-boundary-toggle"
              :title="flowControlCollapsed ? '展开右侧工作台' : '收起右侧工作台'"
              @click="flowControlCollapsed = !flowControlCollapsed"
            >
              <span>{{ flowControlCollapsed ? '‹' : '›' }}</span
              ><em v-if="flowControlCollapsed && budgetReminders.length">{{ budgetReminders.length }}</em>
            </button>
            <template v-if="!flowControlCollapsed">
              <section v-if="isEditing" class="flow-revenue-summary">
                <header><strong>收益测算</strong><span>关键指标</span></header>
                <div v-for="metric in metrics.slice(0, 4)" :key="metric.label">
                  <span>{{ metric.label }}</span
                  ><b>{{ metric.value }}</b>
                </div>
              </section>
              <section class="flow-navigation-card">
                <div class="flow-control-toggle">
                  <List /><span>模块导航</span
                ></div
                ><button
                  v-for="item in budgetModules"
                  :key="item.id"
                  :class="[
                    'flow-control-item',
                    { active: activeSection === item.id },
                  ]"
                  @click="jumpFromFlowControl(item.id)"
                >
                  <span>{{ item.order }}</span
                  ><b>{{ item.label }}</b
                  >
                </button>
              </section>
              <section
                v-if="budgetReminders.length"
                class="flow-status-reminders contract-status-reminders"
              >
                <div><b>风险与提醒</b><span>{{ budgetReminders.length }}项</span></div>
                <button
                  v-for="item in budgetReminders"
                  :key="item.text"
                  :class="[
                    'risk-item',
                    item.level === 'risk' ? 'risk-critical' : 'risk-normal',
                    { 'risk-amount': item.level === 'risk' && item.riskValue && item.riskValue !== '黑名单' },
                  ]"
                  @click="jumpFromFlowControl(item.target)"
                >
                  <span>{{ item.text }}{{ item.suffix || '' }}</span>
                  <strong
                    v-if="item.riskValue"
                    :class="item.riskValue === '黑名单' ? 'risk-status-tag' : item.level === 'risk' ? 'risk-value' : item.tagValue ? 'reminder-status-tag' : 'reminder-value'"
                    >{{ item.riskValue }}</strong
                  >
                </button>
              </section>
            </template>
          </aside>
        </div>
      </section>
    </main>

    <el-dialog v-model="showCloseConfirm" title="离开此页面？" width="420px">
      <p>当前内容尚未保存，离开后本次修改将不会保留。</p>
      <template #footer
        ><el-button @click="showCloseConfirm = false">继续编辑</el-button
        ><el-button type="danger" plain @click="confirmClose"
          >放弃修改</el-button
        ><el-button type="primary" @click="saveThenClose"
          >保存草稿并离开</el-button
        ></template
      >
    </el-dialog>
    <el-dialog
      v-model="showAuditDialog"
      :title="auditDialog === 'approve' ? '确认通过审批' : '确认驳回申请'"
      width="440px"
    >
      <el-alert
        :type="auditDialog === 'approve' ? 'success' : 'warning'"
        :closable="false"
        :title="
          auditDialog === 'approve'
            ? '通过后将流转至下一审批节点'
            : '驳回后单据将退回申请人修改'
        "
      />
      <el-input
        v-model="approvalComment"
        type="textarea"
        :rows="4"
        class="dialog-comment"
        :placeholder="
          auditDialog === 'reject'
            ? '请输入驳回原因（必填）'
            : '审批意见（选填）'
        "
      />
      <template #footer
        ><el-button @click="auditDialog = ''">取消</el-button
        ><el-button
          :type="auditDialog === 'approve' ? 'primary' : 'danger'"
          @click="completeAudit"
          >确认{{ auditDialog === "approve" ? "通过" : "驳回" }}</el-button
        ></template
      >
    </el-dialog>
    <el-dialog
      v-model="productDialogVisible"
      title="添加商品"
      width="520px"
      :close-on-click-modal="false"
    >
      <div class="reuse-original-dialog-note"><InfoFilled /><span>沿用原商品选择弹窗，本次不做修改</span></div>
      <template #footer
        ><el-button type="primary" @click="productDialogVisible = false">知道了</el-button></template
      >
    </el-dialog>
    <el-dialog v-model="advancedSearchVisible" title="高级搜索" width="720px">
      <el-form :model="advancedFilters" label-position="top"
        ><el-row :gutter="18"
          ><el-col :span="12"
            ><el-form-item label="预算单编号"
              ><el-input
                v-model="advancedFilters.code"
                clearable /></el-form-item></el-col
          ><el-col :span="12"
            ><el-form-item label="采购/销售责任人"
              ><el-input
                v-model="advancedFilters.owner"
                clearable /></el-form-item></el-col
          ><el-col :span="12"
            ><el-form-item label="供应商/客户"
              ><el-input
                v-model="advancedFilters.supplier"
                clearable /></el-form-item></el-col
          ><el-col :span="12"
            ><el-form-item label="业务类型"
              ><el-select v-model="advancedFilters.type" clearable
                ><el-option
                  v-for="type in businessTypes"
                  :key="type"
                  :label="type"
                  :value="type" /></el-select></el-form-item></el-col
          ><el-col :span="12"
            ><el-form-item label="审批状态"
              ><el-select v-model="advancedFilters.status" clearable
                ><el-option
                  v-for="status in ['审批中', '审批完成', '草稿']"
                  :key="status"
                  :label="status"
                  :value="status" /></el-select></el-form-item></el-col
          ><el-col :span="12"
            ><el-form-item label="创建时间"
              ><el-date-picker
                v-model="advancedFilters.dateRange"
                type="daterange"
                value-format="YYYY-MM-DD" /></el-form-item></el-col></el-row
      ></el-form>
      <template #footer
        ><el-button @click="resetAdvancedSearch">重置</el-button
        ><el-button type="primary" @click="applyAdvancedSearch"
          >查询</el-button
        ></template
      >
    </el-dialog>
    <el-dialog v-model="modificationVisible" title="预算修改记录" width="900px"
      ><div class="record-budget-code">
        预算单编号：{{ modificationBudget?.code }}
      </div>
      <el-table :data="modificationRecords" border
        ><el-table-column
          prop="version"
          label="版本"
          width="80" /><el-table-column
          prop="field"
          label="修改字段"
          width="150" /><el-table-column
          prop="before"
          label="修改前"
          min-width="170" /><el-table-column
          prop="after"
          label="修改后"
          min-width="170" /><el-table-column
          prop="user"
          label="修改人"
          width="100" /><el-table-column
          prop="time"
          label="修改时间"
          width="170" /></el-table
    ></el-dialog>
    <el-dialog v-model="pendingContractVisible" title="待提交合同" width="900px"
      ><el-table :data="pendingContracts" border
        ><el-table-column prop="budgetCode" label="来源预算单" width="180"
          ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openBudgetByCode(row.budgetCode)">{{ row.budgetCode }}</el-link></template></el-table-column><el-table-column
          prop="contractType"
          label="合同类型"
          width="120"
        /><el-table-column
          prop="enterprise"
          label="供应商/客户"
          min-width="190"
        /><el-table-column
          prop="created"
          label="暂存时间"
          width="170"
        /><el-table-column label="操作" width="100"
          ><template #default="{ row }"
            ><el-button link type="primary" @click="continueContract(row)"
              >继续填写</el-button
            ></template
          ></el-table-column
        ></el-table
      ></el-dialog
    >
    <el-dialog
      v-model="budgetChangePreviewVisible"
      :title="budgetChangePreviewReadonly ? '预算修改记录' : '预算修改预览'"
      width="1120px"
      append-to-body
      destroy-on-close
      :close-on-click-modal="false"
      class="budget-change-preview-dialog"
    >
      <div class="budget-change-dialog-meta">
        <span>预算单编号：{{ activeContractChangePage?.data?.budgetCode || documentData.code }}</span>
        <span>{{ budgetChangePreviewReadonly ? '查看预算单修改内容' : '确认变更内容后提交审批' }}</span>
      </div>
      <div class="change-flow-notice">
        <InfoFilled />
        <span>以下变更涉及已关联的合同，预算修改审批通过后，将根据所选合同编号通知对应合同负责人，并创建合同变更待办。</span>
      </div>

      <section v-if="budgetPreviewContractGroups.length" class="budget-change-dialog-section">
        <h3>合同变更通知</h3>
        <div v-for="direction in budgetPreviewContractGroups" :key="direction.key" class="budget-contract-direction">
          <div class="budget-contract-direction-title">
            <strong>{{ direction.title }}</strong>
            <span>{{ direction.tip }}</span>
          </div>
          <div v-for="product in direction.products" :key="direction.key + product.skuCode" class="budget-change-product-group">
            <h4><el-tag v-if="isLowFlowGoods(product)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag>{{ product.skuName }}</h4>
            <el-checkbox-group v-model="product.selectedContracts" :disabled="budgetChangePreviewReadonly">
              <el-checkbox v-for="contract in product.contracts" :key="contract" :label="contract">{{ contract }}</el-checkbox>
            </el-checkbox-group>
          </div>
        </div>
      </section>

      <section class="budget-change-dialog-section">
        <h3>单据信息变更</h3>
        <el-table :data="budgetChangeSummaryPreview" border size="small">
          <el-table-column prop="field" label="字段" min-width="190" />
          <el-table-column prop="before" label="原值" min-width="150" align="right" />
          <el-table-column prop="after" label="调整后的值" min-width="150" align="right" />
          <el-table-column prop="delta" label="变化值" min-width="150" align="right" />
        </el-table>
      </section>

      <section class="budget-change-dialog-section">
        <h3>商品信息变更</h3>
        <div v-for="product in budgetChangedGoodsPreview" :key="product.skuCode" class="budget-product-change-card">
          <div class="budget-product-change-title">
            <el-tag type="warning" size="small">修改</el-tag>
            <span><el-tag v-if="isLowFlowGoods(product)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag>SPU名称 {{ product.spuName }}</span>
            <span>SKU名称 {{ product.skuName }}</span>
          </div>
          <el-table :data="product.rows" border size="small">
            <el-table-column prop="changeType" label="修改类型" width="90" />
            <el-table-column prop="spuName" label="SPU名称" min-width="185" show-overflow-tooltip><template #default="{ row }"><span class="goods-name-with-warning"><el-tag v-if="isLowFlowGoods(row)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag><span>{{ row.spuName }}</span></span></template></el-table-column>
            <el-table-column prop="skuName" label="SKU名称" min-width="210" show-overflow-tooltip />
            <el-table-column prop="purchaseQuantity" label="外采数量" width="105" align="right" />
            <el-table-column prop="purchasePrice" label="单台外采价" width="125" align="right" />
            <el-table-column prop="stockQuantity" label="使用库存数量" width="125" align="right" />
            <el-table-column prop="salePrice" label="单台销售价" width="125" align="right" />
          </el-table>
        </div>
      </section>

      <section class="budget-change-dialog-section change-reason-form">
        <el-form label-position="top">
          <el-form-item label="修改原因" required>
            <el-input
              v-if="!budgetChangePreviewReadonly"
              v-model="budgetChangeReason"
              type="textarea"
              :rows="3"
              maxlength="500"
              show-word-limit
              placeholder="请填写本次预算修改原因"
            />
            <div v-else class="budget-change-reason-readonly">{{ budgetChangeReason }}</div>
          </el-form-item>
        </el-form>
      </section>

      <template #footer>
        <el-button v-if="budgetChangePreviewReadonly" @click="budgetChangePreviewVisible = false">关闭</el-button>
        <template v-else>
          <el-button @click="budgetChangePreviewVisible = false">返回修改</el-button>
          <el-button type="primary" @click="confirmBudgetChangeSubmit">确认提交</el-button>
        </template>
      </template>
    </el-dialog>

    <Teleport to="body">
      <section
        v-if="activeContractChangePage"
        :class="['document-page', 'contract-change-page', { 'contract-change-readonly': contractChangeReadonly, 'workbench-collapsed': contractChangeWorkbenchCollapsed }]"
      >
        <header class="document-header contract-detail-summary-header contract-change-header">
          <div class="title-block">
            <div class="eyebrow">FA业务 / FA-囤货分销</div>
            <h1>
              <span>{{ contractChangePageDisplayTitle }}</span>
              <span class="document-title-code">{{ contractChangeDocumentCode }}</span>
              <el-tag :type="contractChangeStatus === '审批中' ? 'warning' : 'info'">
                {{ contractChangeStatus }}
              </el-tag>
              <el-button
                v-if="contractChangeReadonly && contractChangeStatus !== '审批中'"
                class="contract-title-download-action"
                type="primary"
                link
                @click="downloadElectronicSealFile"
                >下载电子用印文件</el-button
              >
            </h1>
            <p class="document-meta">
              <span>原合同：<el-link type="primary">{{ activeContractChangePage.data.code }}</el-link></span>
              <span>{{ activeContractChangePage.data.type === "purchase" ? "供应商" : "客户" }}：<el-link type="primary" @click="openContractPartyDetail(activeContractChangePage.data.enterprise, activeContractChangePage.data.type)">{{ activeContractChangePage.data.enterprise }}</el-link></span>
              <span>合同负责人：<el-link type="primary" @click="openOwnerDetail(activeContractChangePage.data.owner)">{{ activeContractChangePage.data.owner }}</el-link></span>
              <span v-if="contractChangeReadonly && contractChangeSealStatus">用印状态：<strong>{{ contractChangeSealStatus }}</strong></span>
              <span>{{ contractChangeReadonly ? `申请时间：${activeContractChangePage.data.appliedAt || '2026-09-11 10:30'}` : '来源：预算修改审批通过后创建待办' }}</span>
            </p>
          </div>
          <div v-if="contractChangeReadonly" class="contract-detail-header-metrics">
            <div><span>变更前合同金额</span><strong>{{ formatContractMoney(contractChangeOriginalAmount) }}</strong></div>
            <div><span>本次调整金额</span><strong>{{ formatContractChangeDifference(contractChangeAmountDifference) }}</strong></div>
            <div><span>变更后合同金额</span><strong>{{ formatContractMoney(contractChangeAfterAmount) }}</strong></div>
            <div><span>变更商品</span><strong>{{ contractChangeGoods.length }}项</strong></div>
          </div>
          <div
            v-if="contractChangeReadonly && contractChangeStatus !== '审批中'"
            class="budget-create-header-actions contract-detail-actions contract-change-completed-actions"
          >
            <el-button
              class="contract-copy-link-action"
              :icon="Link"
              @click="copyActiveContractLink"
              >复制链接</el-button
            >
            <span class="contract-action-divider" aria-hidden="true"></span>
            <el-button type="primary" @click="openContractArchive(activeContractChangePage.data)">归档</el-button>
          </div>
        </header>

        <div class="document-layout">
          <div class="approval-page-main">
          <div ref="contractChangeScrollArea" class="document-scroll" @scroll="updateContractChangeCurrentModule">
            <article id="contract-change-reason" class="section-card">
              <SectionTitle number="01" title="修改原因" />
              <el-input v-if="contractChangeEditable" v-model="contractChangeReason" type="textarea" :rows="3" maxlength="500" show-word-limit />
              <p v-else class="contract-change-reason-readonly">{{ contractChangeReason }}</p>
            </article>

            <article id="contract-change-budget" class="section-card">
              <SectionTitle number="02" title="预算变更记录" />
              <div class="change-summary-grid">
                <div><span>关联预算单</span><el-link type="primary" @click="openBudgetByCode(activeContractChangePage.data.budgetCode)">{{ activeContractChangePage.data.budgetCode }}</el-link></div>
              </div>
              <el-collapse v-model="activeBudgetChangeRecord" accordion class="budget-record-collapse">
                <el-collapse-item v-for="record in contractBudgetChangeRecords" :key="record.code" :name="record.code">
                  <template #title>
                    <div class="budget-record-title">
                      <strong>{{ record.title }}</strong>
                      <span>申请人：{{ record.applicant }}</span>
                      <span>申请时间：{{ record.changedAt }}</span>
                      <span class="budget-record-summary">涉及{{ record.goodsCount }}个商品</span>
                    </div>
                  </template>
                  <div class="budget-record-content">
                    <h4>单据信息变更</h4>
                    <el-table :data="record.summary" border size="small">
                      <el-table-column type="index" label="序号" width="64" />
                      <el-table-column prop="field" label="字段" min-width="180" />
                      <el-table-column prop="before" label="原值" min-width="150" align="right" />
                      <el-table-column prop="after" label="调整后的值" min-width="150" align="right" />
                      <el-table-column prop="delta" label="变化值" min-width="150" align="right" />
                    </el-table>
                    <h4>商品信息</h4>
                    <el-table
                      :data="budgetRecordGoodsRows(record)"
                      :span-method="budgetRecordGoodsSpanMethod"
                      border
                      size="small"
                      class="budget-record-goods-table"
                    >
                      <el-table-column label="变更类型" width="92" align="center">
                        <template #default="{ row }"><el-tag type="warning" size="small">{{ row.productChangeType }}</el-tag></template>
                      </el-table-column>
                      <el-table-column prop="valueType" label="对比项" width="76" align="center" />
                      <el-table-column prop="spuName" label="SPU名称" min-width="185" show-overflow-tooltip><template #default="{ row }"><span class="goods-name-with-warning"><el-tag v-if="isLowFlowGoods(row)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag><span>{{ row.spuName }}</span></span></template></el-table-column>
                      <el-table-column prop="skuName" label="SKU名称" min-width="220" show-overflow-tooltip />
                      <el-table-column prop="purchaseQuantity" label="外采数量" width="105" align="right" />
                      <el-table-column prop="purchasePrice" label="单台外采价" width="125" align="right" />
                      <el-table-column prop="stockQuantity" label="使用库存数量" width="125" align="right" />
                      <el-table-column prop="salePrice" label="单台销售价" width="125" align="right" />
                    </el-table>
                    <div class="budget-record-reason"><span>修改原因</span><strong>{{ record.reason }}</strong></div>
                  </div>
                </el-collapse-item>
              </el-collapse>
            </article>

            <article id="contract-change-original" class="section-card">
              <SectionTitle number="03" title="原合同基础信息" />
              <div class="change-summary-grid">
                <div><span>原合同编号</span><el-link type="primary">{{ activeContractChangePage.data.code }}</el-link></div>
                <div><span>原合同签约金额</span><strong>{{ formatContractMoney(contractChangeOriginalSignedAmount) }}</strong></div>
                <div><span>合同类型</span><strong>{{ activeContractChangePage.data.typeLabel }}</strong></div>
                <div><span>业务类型</span><strong>FA业务 / FA-囤货分销</strong></div>
                <div><span>{{ activeContractChangePage.data.type === "purchase" ? "供应商" : "客户" }}</span><el-link type="primary" @click="openContractPartyDetail(activeContractChangePage.data.enterprise, activeContractChangePage.data.type)">{{ activeContractChangePage.data.enterprise }}</el-link></div>
                <div><span>合同签署主体</span><strong>{{ activeContractChangePage.data.type === "purchase" ? "四川科瑞供应链管理有限公司" : "四川科瑞商贸有限公司" }}</strong></div>
                <div><span>业务单元</span><strong>西南业务部</strong></div>
                <div><span>合同负责人</span><el-link type="primary" @click="openOwnerDetail(activeContractChangePage.data.owner)">{{ activeContractChangePage.data.owner }}</el-link></div>
              </div>
            </article>

            <article id="contract-change-content" class="section-card wide-card">
              <SectionTitle number="04" title="合同变化">
                <el-button v-if="contractChangeEditable" type="primary" :icon="Plus" @click="addContractChangeGoods">新增商品</el-button>
              </SectionTitle>
              <div class="contract-change-comparison-group contract-change-field-group">
              <h4 class="contract-change-section-title">合同信息变化</h4>
              <div class="contract-change-field-diff-block">
                <div class="contract-change-field-diff-note">仅展示本次发生变化的合同字段</div>
                <el-table
                  :data="contractChangeFieldDifferenceRows"
                  :cell-class-name="contractChangeFieldDifferenceCellClassName"
                  border
                  size="small"
                  class="contract-change-field-diff-table"
                  empty-text="合同字段无变化"
                >
                  <el-table-column type="index" label="序号" width="72" />
                  <el-table-column prop="field" label="字段" min-width="170" />
                  <el-table-column prop="originalValue" label="原值" min-width="260" show-overflow-tooltip />
                  <el-table-column prop="afterValue" label="调整后的值" min-width="260" show-overflow-tooltip />
                  <el-table-column prop="changeNote" label="变化值" min-width="150" />
                </el-table>
              </div>
              </div>
              <div class="contract-change-comparison-group contract-change-product-group">
              <h4 class="contract-change-section-title">商品信息变化</h4>
              <el-table
                :data="contractChangeGoodsCompareRows"
                :span-method="contractChangeGoodsCompareSpanMethod"
                :cell-class-name="contractChangeGoodsCompareCellClassName"
                border
                class="contract-change-goods-compare-table"
              >
                <el-table-column prop="productChangeType" label="修改类型" width="92" align="center" fixed="left"><template #default="{ row }"><el-tag :type="row.product.isNew ? 'success' : 'warning'" size="small" effect="plain">{{ row.productChangeType }}</el-tag></template></el-table-column>
                <el-table-column prop="valueType" label="对比项" width="76" align="center" fixed="left" />
                <el-table-column prop="spuName" label="SPU名称" min-width="190" fixed="left"><template #default="{ row }"><span class="goods-name-with-warning"><el-tag v-if="isLowFlowGoods(row.product)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag><span>{{ row.spuName }}</span></span></template></el-table-column>
                <el-table-column prop="skuCode" label="SKU编码" min-width="165" fixed="left" />
                <el-table-column prop="skuName" label="SKU名称" min-width="280" fixed="left" show-overflow-tooltip />
                <el-table-column prop="specModel" label="配置说明" min-width="180" show-overflow-tooltip><template #default="{ row }">{{ row.specModel || '—' }}</template></el-table-column>
                <el-table-column prop="quantity" :label="activeContractChangePage.data.type === 'sale' ? '销售数量' : '采购数量'" width="145" align="right"><template #default="{ row }"><el-input-number v-if="contractChangeEditable && row.valueType === '新'" v-model="row.product.quantity" :min="0" controls-position="right" /><span v-else>{{ row.quantity == null ? '—' : row.quantity }}</span></template></el-table-column>
                <el-table-column prop="price" :label="activeContractChangePage.data.type === 'sale' ? '单台销售价' : '单台采购价'" width="150" align="right"><template #default="{ row }"><el-input-number v-if="contractChangeEditable && row.valueType === '新'" v-model="row.product.price" :min="0" :precision="2" controls-position="right" /><span v-else>{{ row.price == null ? '—' : formatContractMoney(row.price) }}</span></template></el-table-column>
                <el-table-column prop="total" label="合计金额" width="140" align="right"><template #default="{ row }">{{ row.total == null ? '—' : formatContractMoney(row.total) }}</template></el-table-column>
                <template v-if="activeContractChangePage.data.type === 'purchase'">
                  <el-table-column prop="budgetQuantity" label="预算数量" width="105" align="right"><template #default="{ row }">{{ row.product.budgetQuantity ?? '—' }}</template></el-table-column>
                  <el-table-column prop="availableQuantity" label="预算可用数量" width="125" align="right"><template #default="{ row }">{{ row.product.availableQuantity ?? '—' }}</template></el-table-column>
                  <el-table-column prop="lastPurchasePrice" label="上次采购单价" width="130" align="right"><template #default="{ row }">{{ row.product.lastPurchasePrice ?? '—' }}</template></el-table-column>
                  <el-table-column prop="currentStockQuantity" label="库存数量" width="105" align="right"><template #default="{ row }">{{ row.product.currentStockQuantity ?? '—' }}</template></el-table-column>
                  <el-table-column prop="referenceSalePrice" label="单台销售价（元）" width="145" align="right"><template #default="{ row }">{{ row.product.referenceSalePrice ?? '—' }}</template></el-table-column>
                  <el-table-column prop="saleCycle" label="预计销售周期（天）" width="155" align="right"><template #default="{ row }">{{ row.product.saleCycle ?? '—' }}</template></el-table-column>
                  <el-table-column prop="priceProtection" label="预提单台价保（元）" width="160" align="right"><template #default="{ row }">{{ row.product.priceProtection ?? '—' }}</template></el-table-column>
                  <el-table-column prop="priceProtectionDate" label="预提价保到账日期" width="155"><template #default="{ row }">{{ row.product.priceProtectionDate || '—' }}</template></el-table-column>
                </template>
                <template v-if="activeContractChangePage.data.type === 'sale' && contractChangeSalesSource === 'budget'">
                  <el-table-column prop="limitPrice" label="销售限价" width="110" align="right"><template #default="{ row }">{{ row.product.limitPrice ?? '—' }}</template></el-table-column>
                  <el-table-column prop="externalPurchaseQuantity" label="外采数量" width="105" align="right"><template #default="{ row }">{{ row.product.externalPurchaseQuantity ?? '—' }}</template></el-table-column>
                  <el-table-column prop="currentStockQuantity" label="当前商品库存量" width="135" align="right"><template #default="{ row }">{{ row.product.currentStockQuantity ?? '—' }}</template></el-table-column>
                  <el-table-column prop="usedStockQuantity" label="使用库存商品数量" width="150" align="right"><template #default="{ row }">{{ row.product.usedStockQuantity ?? '—' }}</template></el-table-column>
                  <el-table-column prop="stockUnitCost" label="库存商品单台成本价（元）" width="190" align="right"><template #default="{ row }">{{ row.product.stockUnitCost ?? '—' }}</template></el-table-column>
                  <el-table-column prop="priceProtection" label="外采商品预提单台价保（元）" width="215" align="right"><template #default="{ row }">{{ row.product.priceProtection ?? '—' }}</template></el-table-column>
                  <el-table-column prop="priceProtectionDate" label="预计价保到账日期" width="150"><template #default="{ row }">{{ row.product.priceProtectionDate || '—' }}</template></el-table-column>
                </template>
                <template v-if="activeContractChangePage.data.type === 'sale' && contractChangeSalesSource === 'salesOrder'">
                  <el-table-column prop="deliveryOrderMode" label="交货单生成方式" width="140"><template #default="{ row }">{{ row.product.deliveryOrderMode || '—' }}</template></el-table-column>
                  <el-table-column prop="partialOutboundAllowed" label="允许部分出库" width="125"><template #default="{ row }">{{ row.product.partialOutboundAllowed || '—' }}</template></el-table-column>
                  <el-table-column prop="limitPrice" label="销售限价" width="110" align="right"><template #default="{ row }">{{ row.product.limitPrice ?? '—' }}</template></el-table-column>
                  <el-table-column prop="outboundWarehouse" label="出库仓库" min-width="180"><template #default="{ row }">{{ row.product.outboundWarehouse || '—' }}</template></el-table-column>
                </template>
                <el-table-column v-if="contractChangeEditable" label="操作" width="80" fixed="right"><template #default="{ row }"><el-button v-if="row.product.isNew" link type="danger" @click="removeContractChangeGoods(row.productIndex)">删除</el-button><span v-else>—</span></template></el-table-column>
              </el-table>
              <div class="goods-table-summary">
                <span>SKU种类：{{ contractChangeGoods.length }}</span>
                <span>合计数量：{{ contractChangeTotalQuantity }}</span>
                <span>合计金额：{{ formatContractMoney(contractChangeAmount) }}</span>
              </div>
              </div>
              <div class="contract-change-comparison-group contract-change-file-group">
              <h4 class="contract-change-section-title">文件信息变化</h4>
              <el-collapse v-model="contractChangeFullInfoExpanded" class="contract-change-full-info-collapse">
              <el-collapse-item name="original">
              <template #title>
                <div class="contract-info-collapse-summary">
                  <strong>查看原合同完整信息</strong>
                  <span>只读 · 合同字段与原合同文件</span>
                </div>
              </template>
              <section class="contract-change-contract-group">
              <div class="change-summary-grid original-contract-field-grid contract-change-generation-grid">
                <div><span>合同情况</span><strong>{{ contractChangeOriginalInfo.contractMode === 'generated' ? '系统生成合同' : '上传合同' }}</strong></div>
              </div>
              <h4 class="contract-change-tertiary-title">金额与结算</h4>
              <div class="change-summary-grid original-contract-field-grid original-contract-key-fields contract-change-settlement-grid">
                <div><span>合同总金额（含税）</span><strong>{{ formatContractMoney(contractChangeOriginalAmount) }}</strong></div>
                <div><span>合同总金额（不含税）</span><strong>{{ formatContractMoney(contractChangeOriginalNetAmount) }}</strong></div>
                <div><span>合同税额</span><strong>{{ formatContractMoney(contractChangeOriginalAmount - contractChangeOriginalNetAmount) }}</strong></div>
                <div><span>合同税率情况</span><strong>{{ contractChangeOriginalInfo.taxRate || '—' }}</strong></div>
                <div class="contract-change-settlement-compact"><span>付款方式</span><strong>{{ contractChangeOriginalInfo.payWay || '—' }}</strong></div>
                <div class="contract-change-settlement-compact"><span>{{ activeContractChangePage.data.type === "purchase" ? "采购账期" : "销售账期" }}</span><strong>{{ contractChangeOriginalInfo.billTime ?? '—' }}天</strong></div>
              </div>
              <el-form v-if="contractChangeOriginalInfo.contractMode === 'generated'" label-position="top">
                <PurchaseContractInfoFields v-if="activeContractChangePage.data.type === 'purchase'" :model="contractChangeOriginalInfo" section="settlement" :amount="formatContractMoney(contractChangeOriginalAmount)" readonly />
                <SaleContractInfoFields v-else :model="contractChangeOriginalInfo" section="settlement" :amount="formatContractMoney(contractChangeOriginalAmount)" readonly />
              </el-form>
              <h4 class="contract-change-tertiary-title">原合同文件</h4>
              <div v-if="contractChangeOriginalInfo.contractMode === 'upload'" class="change-summary-grid original-contract-field-grid"><div><span>合同编号</span><strong>{{ contractChangeOriginalInfo.code || '—' }}</strong></div></div>
              <el-table :data="contractChangeFiles.filter(file => file.source === '原合同文件')" border size="small">
                <el-table-column prop="name" label="文件名" min-width="240"><template #default="{ row }"><el-link type="primary" @click="previewContractFile(row)">{{ activeContractChangePage.data.type === 'purchase' ? row.name : row.name.replace('采购', '销售') }}</el-link></template></el-table-column>
                <el-table-column prop="size" label="大小" width="100" /><el-table-column prop="version" label="版本" width="90" />
                <el-table-column prop="companyTemplate" label="是否公司模板" width="130" />
                <el-table-column label="是否配置印章" width="130"><template #default="{ row }">{{ row.sealConfigured ? '是' : '否' }}</template></el-table-column>
                <el-table-column prop="sealCount" label="配置印章数量" width="130" align="center" />
              </el-table>
              <template v-if="contractChangeOriginalInfo.contractMode === 'generated'">
                <h4 class="contract-change-tertiary-title">交付与履约</h4>
                <el-form label-position="top">
                  <PurchaseContractInfoFields v-if="activeContractChangePage.data.type === 'purchase'" :model="contractChangeOriginalInfo" section="delivery" :amount="formatContractMoney(contractChangeOriginalAmount)" readonly />
                  <SaleContractInfoFields v-else :model="contractChangeOriginalInfo" section="delivery" :amount="formatContractMoney(contractChangeOriginalAmount)" readonly />
                </el-form>
              </template>
              <h4 class="contract-change-tertiary-title">用印信息</h4>
              <div class="change-summary-grid original-contract-field-grid">
                <div><span>用印方式</span><strong>{{ contractChangeOriginalInfo.printingMethod || '—' }}</strong></div><div><span>用印情况</span><strong>{{ contractChangeOriginalInfo.printingSituation || '—' }}</strong></div>
                <div><span>印章需求</span><strong>{{ contractChangeOriginalInfo.sealRequirements || '—' }}</strong></div>
                <div v-if="['其他', '其他印章'].includes(contractChangeOriginalInfo.sealRequirements)"><span>其他印章</span><strong>{{ contractChangeOriginalInfo.otherSealRemark || '—' }}</strong></div>
                <div v-if="contractChangeOriginalInfo.printingMethod === '电子用印'"><span>审批后自动用印</span><strong>{{ contractChangeOriginalInfo.autoSeal ? '是' : '否' }}</strong></div>
                <div><span>是否需要邮寄</span><strong>{{ contractChangeOriginalInfo.needMail ? '是' : '否' }}</strong></div>
                <div><span>收件人信息</span><strong>{{ contractChangeOriginalInfo.receiveInfo || '—' }}</strong></div>
              </div>
              <h4 class="contract-change-tertiary-title">附件与说明</h4>
              <div class="change-summary-grid original-contract-field-grid">
                <div><span>附件</span><template v-if="contractChangeOriginalInfo.otherFiles?.length"><el-link v-for="file in contractChangeOriginalInfo.otherFiles" :key="file.name" type="primary" @click="previewContractFile(file)">{{ file.name }}</el-link></template><strong v-else>—</strong></div>
                <div><span>备注</span><strong>{{ contractChangeOriginalInfo.remark || '—' }}</strong></div>
              </div>
              </section>
              </el-collapse-item>

              <el-collapse-item name="current">
              <template #title>
                <div class="contract-info-collapse-summary">
                  <strong>查看本次变更完整信息及文件</strong>
                  <span>{{ contractChangeEditable ? '填写合同字段并上传变更文件' : '合同字段与本次变更文件' }}</span>
                </div>
              </template>
              <section class="contract-change-contract-group">
              <template v-if="contractChangeEditable">
              <el-form label-position="top">
                <el-form-item label="合同情况" required class="contract-mode-form-item">
                  <el-radio-group v-model="contractChangeFileMode" class="contract-mode-cards contract-change-mode-cards">
                    <el-radio label="upload">
                      <strong>上传合同</strong>
                    </el-radio>
                    <el-radio label="generated">
                      <strong>系统生成合同</strong>
                    </el-radio>
                  </el-radio-group>
                </el-form-item>
                <el-row v-if="contractChangeFileMode === 'framework'" :gutter="16">
                  <el-col :span="6">
                    <el-form-item label="选择框架协议">
                      <div class="framework-agreement-selector" @click="contractChangeEditable && openFrameworkAgreementDialog()">
                        <el-input model-value="KJXY-2026-0086" readonly />
                        <el-button v-if="contractChangeEditable" type="primary" plain>选择</el-button>
                      </div>
                    </el-form-item>
                  </el-col>
                  <el-col :span="6">
                    <el-form-item label="框架协议附件"><el-link type="primary">框架协议正文-KJXY-2026-0086.pdf</el-link></el-form-item>
                  </el-col>
                </el-row>
                <el-row v-if="contractChangeFileMode === 'upload'" :gutter="16">
                  <el-col :span="6">
                    <el-form-item label="变更文件编号" required>
                      <div class="contract-code-action">
                        <el-input v-model="contractChangeContractCode" placeholder="请输入合同编号" />
                        <el-button v-if="contractChangeEditable" @click="generateContractChangeCode">生成合同编号</el-button>
                      </div>
                    </el-form-item>
                  </el-col>
                </el-row>
                <div v-if="contractChangeFileMode !== 'framework' || activeContractChangePage.data.type === 'purchase'" class="contract-field-group-title contract-change-tertiary-title">金额与结算</div>
                <el-row :gutter="16">
                  <template v-if="contractChangeFileMode !== 'framework'">
                    <el-col :span="6"><el-form-item label="合同总金额（含税）"><el-input :model-value="formatContractMoney(contractChangeAmount)" disabled /></el-form-item></el-col>
                    <el-col :span="6"><el-form-item label="合同总金额（不含税）"><el-input :model-value="formatContractMoney(contractChangeNetAmount)" disabled /></el-form-item></el-col>
                    <el-col :span="6"><el-form-item label="合同税额"><el-input :model-value="formatContractMoney(contractChangeAmount - contractChangeNetAmount)" disabled /></el-form-item></el-col>
                    <el-col :span="6"><el-form-item label="合同税率情况"><el-select v-model="contractChangeTerms.taxRate"><el-option v-for="rate in 20" :key="rate" :label="`${rate}%`" :value="`${rate}%`" /></el-select></el-form-item></el-col>
                  </template>
                  <el-col v-if="contractChangeFileMode !== 'framework' || activeContractChangePage.data.type === 'purchase'" :span="6"><el-form-item label="付款方式"><el-select v-model="contractChangeTerms.payWay"><el-option label="货到付款" value="货到付款" /><el-option label="款到发货" value="款到发货" /><el-option label="分阶段付款" value="分阶段付款" /></el-select></el-form-item></el-col>
                  <template v-if="contractChangeFileMode !== 'framework'">
                    <el-col :span="6"><el-form-item :label="activeContractChangePage.data.type === 'purchase' ? '采购账期（天）' : '销售账期（天）'"><el-input v-model="contractChangeTerms.billTime" inputmode="numeric"><template #suffix>天</template></el-input></el-form-item></el-col>
                    <el-col v-if="contractChangeFileMode === 'generated'" :span="24"><PurchaseContractInfoFields v-if="activeContractChangePage.data.type === 'purchase'" :model="contractChangeTerms" section="settlement" :amount="formatContractMoney(contractChangeAmount)" /><SaleContractInfoFields v-else :model="contractChangeTerms" section="settlement" :amount="formatContractMoney(contractChangeAmount)" /></el-col>
                  </template>
                </el-row>
              </el-form>
              </template>
              <template v-else>
                <div class="change-summary-grid contract-change-readonly-grid contract-change-generation-grid">
                  <div><span>合同情况</span><strong>{{ contractChangeFileMode === 'generated' ? '系统生成合同' : contractChangeFileMode === 'framework' ? '适用框架协议' : '上传合同' }}</strong></div>
                  <div v-if="contractChangeFileMode === 'upload'"><span>变更文件编号</span><strong>{{ contractChangeContractCode }}</strong></div>
                  <div v-else-if="contractChangeFileMode === 'framework'"><span>选择框架协议</span><el-link type="primary">KJXY-2026-0086</el-link></div>
                  <div v-if="contractChangeFileMode === 'framework'"><span>框架协议附件</span><el-link type="primary">框架协议正文-KJXY-2026-0086.pdf</el-link></div>
                </div>
                <div v-if="contractChangeFileMode !== 'framework' || activeContractChangePage.data.type === 'purchase'" class="contract-field-group-title contract-change-tertiary-title">金额与结算</div>
                <div class="change-summary-grid contract-change-readonly-grid contract-change-settlement-grid">
                  <template v-if="contractChangeFileMode !== 'framework'">
                    <div><span>合同总金额（含税）</span><strong>{{ formatContractMoney(contractChangeAmount) }}</strong></div>
                    <div><span>合同总金额（不含税）</span><strong>{{ formatContractMoney(contractChangeNetAmount) }}</strong></div>
                    <div><span>合同税额</span><strong>{{ formatContractMoney(contractChangeAmount - contractChangeNetAmount) }}</strong></div>
                    <div><span>合同税率情况</span><strong>{{ contractChangeTerms.taxRate }}</strong></div>
                  </template>
                  <div v-if="contractChangeFileMode !== 'framework' || activeContractChangePage.data.type === 'purchase'" class="contract-change-settlement-compact"><span>付款方式</span><strong>{{ contractChangeTerms.payWay }}</strong></div>
                  <template v-if="contractChangeFileMode !== 'framework'">
                    <div class="contract-change-settlement-compact"><span>{{ activeContractChangePage.data.type === 'purchase' ? '采购账期' : '销售账期' }}</span><strong>{{ contractChangeTerms.billTime }}天</strong></div>
                    <el-form v-if="contractChangeFileMode === 'generated'" label-position="top" class="contract-change-settlement-rule"><PurchaseContractInfoFields v-if="activeContractChangePage.data.type === 'purchase'" :model="contractChangeTerms" section="settlement" :amount="formatContractMoney(contractChangeAmount)" readonly /><SaleContractInfoFields v-else :model="contractChangeTerms" section="settlement" :amount="formatContractMoney(contractChangeAmount)" readonly /></el-form>
                  </template>
                </div>
              </template>

              <div class="contract-file-section-heading">
                <h4 class="contract-change-tertiary-title">{{ contractChangeFileMode === 'framework' ? '订单证明文件' : '合同变更文件' }}</h4>
              </div>
              <div v-if="contractChangeEditable" class="contract-file-table-toolbar">
                <el-upload action="#" :auto-upload="false" :show-file-list="false" :limit="10" :on-change="handleContractChangeFileUpload">
                  <el-button class="compact-upload-trigger" type="primary" link :icon="Upload">{{ contractChangeFileMode === 'framework' ? '上传订单证明文件' : '上传合同变更文件' }}</el-button>
                </el-upload>
                <span>上限10个，最大100MB/个</span>
              </div>
              <el-table :data="contractChangeFiles.filter(file => file.source !== '原合同文件')" border size="small" class="contract-file-table" empty-text="暂未上传合同变更文件">
                <el-table-column prop="name" label="文件名" min-width="250">
                  <template #default="{ row }"><el-link type="primary" @click="previewContractFile(row)">{{ row.name }}</el-link></template>
                </el-table-column>
                <el-table-column prop="size" label="大小" width="90" />
                <el-table-column v-if="contractChangeFileMode !== 'framework'" prop="version" label="版本" width="80" />
                <el-table-column v-if="contractChangeFileMode !== 'framework'" prop="companyTemplate" label="是否公司模板" width="130">
                  <template #default="{ row }"><el-tag :type="row.companyTemplate === '是' ? 'success' : 'info'">{{ row.companyTemplate }}</el-tag></template>
                </el-table-column>
                <el-table-column v-if="contractChangeFileMode !== 'framework'" prop="sealConfigured" label="是否配置印章" width="125">
                  <template #default="{ row }"><el-tag :type="row.sealConfigured ? 'success' : 'info'">{{ row.sealConfigured ? '是' : '否' }}</el-tag></template>
                </el-table-column>
                <el-table-column v-if="contractChangeFileMode !== 'framework'" prop="sealCount" label="配置印章数量" width="125" align="center" />
                <el-table-column v-if="contractChangeEditable" label="操作" width="145">
                  <template #default="{ row }">
                    <el-button v-if="contractChangeFileMode !== 'framework'" link type="primary" @click="configureSeal(row)">配置印章</el-button>
                    <el-button link type="danger" @click="removeContractChangeFile(row)">删除</el-button>
                  </template>
                </el-table-column>
              </el-table>

              <template v-if="contractChangeFileMode === 'generated'">
                <h4 class="contract-change-tertiary-title">交付与履约</h4>
                <el-form label-position="top">
                  <PurchaseContractInfoFields v-if="activeContractChangePage.data.type === 'purchase'" :model="contractChangeTerms" section="delivery" :amount="formatContractMoney(contractChangeAmount)" :readonly="!contractChangeEditable" />
                  <SaleContractInfoFields v-else :model="contractChangeTerms" section="delivery" :amount="formatContractMoney(contractChangeAmount)" :readonly="!contractChangeEditable" @add-address="contractChangeTerms.shippingAddressList.push({ contact: '', phone: '', provinceCityDistrict: '', receiveAddress: '' })" @remove-address="contractChangeTerms.shippingAddressList.splice($event, 1)" />
                </el-form>
              </template>
              <template v-if="contractChangeFileMode !== 'framework'">
                <template v-if="contractChangeEditable">
                <h4 class="contract-change-tertiary-title">用印信息</h4>
                <el-form label-position="top">
                  <el-row :gutter="16">
                    <el-col :span="8"><el-form-item label="用印方式"><el-select v-model="contractChangeSeal.printingMethod"><el-option label="电子用印" value="电子用印" /><el-option label="线下用印" value="线下用印" /></el-select></el-form-item></el-col>
                    <el-col :span="8"><el-form-item label="用印情况"><el-select v-model="contractChangeSeal.printingSituation"><el-option label="双方用印" value="双方用印" /><el-option label="我方用印" value="我方用印" /><el-option label="对方用印" value="对方用印" /></el-select></el-form-item></el-col>
                    <el-col :span="8"><el-form-item label="印章需求"><el-input v-model="contractChangeSeal.sealRequirements" /></el-form-item></el-col>
                    <el-col v-if="['其他', '其他印章'].includes(contractChangeSeal.sealRequirements)" :span="8"><el-form-item label="其他印章"><el-input v-model="contractChangeSeal.otherSealRemark" /></el-form-item></el-col>
                    <el-col :span="24" class="contract-switch-pair">
                      <div><el-form-item label="审批后自动用印"><el-switch v-model="contractChangeSeal.autoSeal" /></el-form-item></div>
                      <div><el-form-item label="是否需要邮寄"><el-switch v-model="contractChangeSeal.needMail" /></el-form-item></div>
                    </el-col>
                    <el-col :span="12"><el-form-item label="收件人信息"><el-input v-model="contractChangeSeal.receiveInfo" /></el-form-item></el-col>
                  </el-row>
                </el-form>
                </template>
                <template v-else>
                    <h4 class="contract-change-tertiary-title">用印信息</h4>
                    <div class="change-summary-grid contract-change-readonly-grid">
                      <div><span>用印方式</span><strong>{{ contractChangeSeal.printingMethod }}</strong></div>
                      <div><span>用印情况</span><strong>{{ contractChangeSeal.printingSituation }}</strong></div>
                      <div><span>印章需求</span><strong>{{ contractChangeSeal.sealRequirements }}</strong></div>
                      <div v-if="['其他', '其他印章'].includes(contractChangeSeal.sealRequirements)"><span>其他印章</span><strong>{{ contractChangeSeal.otherSealRemark || '—' }}</strong></div>
                      <div><span>审批后自动用印</span><strong>{{ contractChangeSeal.autoSeal ? '是' : '否' }}</strong></div>
                      <div><span>是否需要邮寄</span><strong>{{ contractChangeSeal.needMail ? '是' : '否' }}</strong></div>
                      <div><span>收件人信息</span><strong>{{ contractChangeSeal.receiveInfo || '—' }}</strong></div>
                    </div>
                </template>
              </template>
              <h4 class="contract-change-tertiary-title">附件与说明</h4>
              <el-form label-position="top">
                <el-row :gutter="16">
                  <el-col :span="12"><el-form-item label="附件">
                    <el-upload v-if="contractChangeEditable" v-model:file-list="contractChangeOtherFiles" action="#" :auto-upload="false"><el-button type="primary" link>上传附件</el-button></el-upload>
                    <template v-else-if="contractChangeOtherFiles.length"><el-link v-for="file in contractChangeOtherFiles" :key="file.name" type="primary" @click="previewContractFile(file)">{{ file.name }}</el-link></template><span v-else>—</span>
                  </el-form-item></el-col>
                  <el-col :span="12"><el-form-item label="备注"><el-input v-if="contractChangeEditable" v-model="contractChangeTerms.remark" type="textarea" :rows="2" /><span v-else>{{ contractChangeTerms.remark || '—' }}</span></el-form-item></el-col>
                </el-row>
              </el-form>
              </section>
              </el-collapse-item>
              </el-collapse>
              </div>
            </article>

            <article v-if="contractChangeReadonly" id="contract-change-impact" class="section-card">
              <SectionTitle number="05" title="影响单据" />
              <el-tabs v-model="contractChangeImpactTab" class="contract-change-impact-tabs">
                <el-tab-pane :label="`订单（${contractChangeAffectedOrderRows.length}）`" name="order">
                  <el-table :data="contractChangeAffectedOrderRows" border size="small" empty-text="暂无受影响的订单">
                    <el-table-column prop="type" label="单据类型" width="140" />
                    <el-table-column prop="code" label="单据编号" min-width="210"><template #default="{ row }"><el-link type="primary" :underline="false" @click="openOrderDetail(row, row.type === '采购订单' ? 'purchase' : 'sale')">{{ row.code }}</el-link></template></el-table-column>
                    <el-table-column prop="status" label="当前状态" width="130" />
                    <el-table-column prop="amount" label="单据金额" width="150" align="right" />
                  </el-table>
                </el-tab-pane>
                <el-tab-pane :label="`出入库（${contractChangeAffectedStockRows.length}）`" name="stock">
                  <el-table :data="contractChangeAffectedStockRows" border size="small" empty-text="暂无受影响的出入库单据">
                    <el-table-column prop="type" label="单据类型" width="140" />
                    <el-table-column prop="code" label="单据编号" min-width="210"><template #default="{ row }"><el-link type="primary">{{ row.code }}</el-link></template></el-table-column>
                    <el-table-column prop="status" label="当前状态" width="130" />
                    <el-table-column prop="executed" label="已执行数量" width="150" align="right" />
                  </el-table>
                </el-tab-pane>
                <el-tab-pane :label="`收付款（${contractChangeAffectedSettlementRows.length}）`" name="settlement">
                  <el-table :data="contractChangeAffectedSettlementRows" border size="small" empty-text="暂无受影响的收付款单据">
                    <el-table-column prop="type" label="单据类型" width="140" />
                    <el-table-column prop="code" label="单据编号" min-width="210"><template #default="{ row }"><el-link type="primary">{{ row.code }}</el-link></template></el-table-column>
                    <el-table-column prop="status" label="当前状态" width="130" />
                    <el-table-column prop="amount" label="已发生金额" width="150" align="right" />
                  </el-table>
                </el-tab-pane>
              </el-tabs>
            </article>

            <article v-if="contractChangeReadonly" id="contract-change-approval" class="section-card">
              <SectionTitle number="06" title="审批进度" />
              <el-table
                :data="approvalProgressRows"
                border
                size="small"
                :row-class-name="approvalProgressRowClass"
                class="approval-progress-table"
              >
                <el-table-column label="节点名称" min-width="260">
                  <template #default="{ row }">
                    <div
                      :class="[
                        'approval-event-name',
                        {
                          'is-cc': row.eventType === 'cc',
                          'is-parallel-child': row.parallelChild,
                        },
                      ]"
                    >
                      <el-tag v-if="row.eventType === 'cc'" type="info" size="small" effect="plain">抄送事件</el-tag>
                      <span v-if="row.parallelChild" class="parallel-branch-line"></span>
                      <strong>{{ row.name }}</strong>
                      <small v-if="row.summary">{{ row.summary }}</small>
                    </div>
                  </template>
                </el-table-column>
                <el-table-column label="审批人" min-width="190">
                  <template #default="{ row }"><span :class="{ 'cc-recipient': row.eventType === 'cc' }">{{ row.approver || '-' }}</span></template>
                </el-table-column>
                <el-table-column label="审批结果" width="130" align="center">
                  <template #default="{ row }">
                    <span v-if="row.group" class="parallel-node-label">{{ row.result }}</span>
                    <span v-else-if="row.eventType === 'cc'" class="cc-event-result">已抄送</span>
                    <el-tag v-else size="small" :type="approvalResultType(row.result)">{{ row.result }}</el-tag>
                  </template>
                </el-table-column>
                <el-table-column label="审批意见" min-width="300">
                  <template #default="{ row }">
                    <el-tooltip :content="approvalOpinionText(row)" :disabled="approvalOpinionText(row).length <= 28" placement="top-start">
                      <span
                        :class="[
                          'approval-opinion-text',
                          {
                            empty: !row.opinion || row.opinion === '-',
                            reject: row.result === '已驳回',
                            returned: row.result === '已退回',
                          },
                        ]"
                      >{{ approvalOpinionText(row) }}</span>
                    </el-tooltip>
                  </template>
                </el-table-column>
                <el-table-column prop="time" label="审批时间" width="180" />
              </el-table>
            </article>

            <article v-if="contractChangeReadonly" id="contract-change-comments" class="section-card approval-comments-card">
              <SectionTitle number="07" title="审批评论" />
              <div class="approval-comment-stream">
                <div v-for="comment in approvalComments" :key="`${comment.user}-${comment.time}`" class="approval-comment-item">
                  <div class="comment-avatar">{{ comment.user.slice(0, 1) }}</div>
                  <div class="approval-comment-body">
                    <div class="approval-comment-meta"><strong>{{ comment.user }}</strong><span>{{ comment.time }}</span></div>
                    <p>{{ comment.content }}</p>
                    <div v-if="comment.reply" class="approval-comment-reply"><strong>{{ comment.reply.user }}回复：</strong>{{ comment.reply.content }}</div>
                    <el-button v-if="activeContractChangePage.contractChangePageMode === 'audit'" link type="primary">回复</el-button>
                  </div>
                </div>
              </div>
              <div v-if="activeContractChangePage.contractChangePageMode === 'audit'" class="approval-comment-editor">
                <el-input v-model="approvalDiscussionComment" type="textarea" :rows="2" maxlength="500" show-word-limit placeholder="补充讨论内容，可@相关人员；此处评论不代表审批结论" />
                <el-button type="primary" :disabled="!approvalDiscussionComment.trim()" @click="sendApprovalDiscussionComment">发表评论</el-button>
              </div>
            </article>
          </div>

            <footer v-if="contractChangeEditable" class="bottom-actions">
              <el-button @click="requestClose(activeTab)">取消</el-button>
              <el-button @click="saveContractChangeDraft">保存草稿</el-button>
              <el-button type="primary" @click="submitContractChange">提交审批</el-button>
            </footer>
            <footer v-if="activeContractChangePage.contractChangePageMode === 'audit'" :class="['approval-operation-dock', 'compact', { 'is-return-mode': approvalDecision === 'return' }]">
              <div class="approval-compact-fields">
                <span class="approval-compact-label">审批操作</span>
                <el-radio-group v-model="approvalDecision"><el-radio value="approve">通过</el-radio><el-radio value="reject">驳回</el-radio><el-radio value="return">退回</el-radio></el-radio-group>
                <el-input v-if="approvalDecision !== 'return'" v-model="approvalOperationRemark" type="textarea" :autosize="{ minRows: 1, maxRows: 3 }" maxlength="500" show-word-limit :placeholder="approvalDecision === 'reject' ? '请输入驳回原因（必填）' : '填写审批意见（选填）'" />
                <el-button v-if="approvalDecision !== 'return'" type="primary" :loading="approvalSubmitting" :disabled="approvalSubmitting" @click="completeContractChangeApproval">提交</el-button>
              </div>
              <div v-if="approvalDecision === 'return'" class="approval-return-panel">
                <div class="approval-return-heading"><strong><i>*</i>退回节点</strong><span>被勾选人处理后，将按原流程继续审批</span></div>
                <el-table :data="approvalReturnNodeRows" border size="small" max-height="160">
                  <el-table-column width="48" align="center"><template #default="{ row }"><el-checkbox v-model="row.selected" /></template></el-table-column>
                  <el-table-column prop="order" label="序号" width="64" />
                  <el-table-column prop="name" label="节点名称" min-width="260" />
                  <el-table-column prop="approver" label="审批人/提交人" min-width="180" />
                  <el-table-column prop="opinion" label="审批意见" min-width="220" />
                </el-table>
                <div class="approval-return-reason"><label><i>*</i>退回原因</label><el-input v-model="approvalOperationRemark" type="textarea" :rows="1" maxlength="500" show-word-limit placeholder="请输入退回原因" /></div>
                <div class="approval-return-actions"><el-button @click="cancelApprovalReturn">取消</el-button><el-button type="primary" :loading="approvalSubmitting" :disabled="approvalSubmitting" @click="completeContractChangeApproval">提交</el-button></div>
              </div>
            </footer>
          </div>

          <aside :class="['contract-side-directory', { collapsed: contractChangeWorkbenchCollapsed }]">
            <button class="workbench-boundary-toggle" @click="contractChangeWorkbenchCollapsed = !contractChangeWorkbenchCollapsed"><span>{{ contractChangeWorkbenchCollapsed ? "‹" : "›" }}</span></button>
            <div v-show="!contractChangeWorkbenchCollapsed" class="contract-side-scroll">
              <section v-if="contractChangeEditable" class="flow-revenue-summary">
                <header><strong>关键指标</strong><span>实时计算</span></header>
                <div><span>变更前合同金额</span><strong>{{ formatContractMoney(contractChangeOriginalAmount) }}</strong></div>
                <div><span>本次调整金额</span><strong>{{ formatContractChangeDifference(contractChangeAmountDifference) }}</strong></div>
                <div><span>变更后合同金额</span><strong>{{ formatContractMoney(contractChangeAfterAmount) }}</strong></div>
              </section>
              <section class="flow-navigation-card">
                <header><strong>模块导航</strong></header>
                <button v-for="item in contractChangeModules" :key="item.id" :class="{ active: currentContractChangeModule === item.id }" @click="jumpToContractChangeModule(item.id)"><span>{{ item.order }}</span><b>{{ item.label }}</b></button>
              </section>
              <div class="flow-status-reminders contract-status-reminders">
                <div><b>风险与提醒</b><span>2项风险 · 1项提醒</span></div>
                <button class="risk-item risk-critical" @click="handleContractChangeRisk('contract-change-impact', '查看本次合同变更关联的订单影响')"><span>已产生订单</span><strong class="risk-status-tag">提交时校验</strong></button>
                <button class="risk-item risk-critical" @click="handleContractChangeRisk('contract-change-impact', '查看本次合同变更对出入库及收付款的影响')"><span>出入库及收付款影响</span><strong class="risk-status-tag">提交时校验</strong></button>
                <button class="risk-item risk-normal" @click="handleContractChangeRisk('contract-change-content', '查看本次合同变更文件')"><span>合同变更文件提交后重新审核</span><strong class="reminder-status-tag">需关注</strong></button>
              </div>
            </div>
          </aside>
        </div>
      </section>
    </Teleport>

    <Teleport to="body"
      ><section
        v-if="activeContractEditPage"
        :class="[
          'document-page',
          'contract-edit-page',
          `mode-${contractDraft.contractMode}`,
          `type-${contractDraft.type}`,
          { 'workbench-collapsed': contractWorkbenchCollapsed },
        ]"
      >
        <header class="document-header">
          <div class="title-block">
            <div class="eyebrow">合同管理 · {{ contractDraft.typeLabel }}</div>
            <h1>
              {{
                contractPageMode === "edit"
                  ? `编辑${contractDraft.typeLabel}`
                  : `创建${contractDraft.typeLabel}`
              }}
            </h1>
          </div>
        </header>
        <div
          ref="contractScrollArea"
          class="document-scroll"
          @scroll="updateContractCurrentModule"
        >
          <div
            v-if="contractPageMode === 'edit'"
            class="edit-scope-panel contract-edit-scope"
          >
            <strong>本次可修改范围</strong
            ><span>{{ contractDraft.type === 'purchase' ? '采购清单' : '销售清单' }}本次数量、合同字段和合同文件可维护</span
            ><span>供应商、业务类型、签署主体等关联字段自动带出</span>
          </div>
          <div class="contract-prototype-content">
            <section
              id="contract-basic-section"
              data-contract-module="contract-basic-section"
              class="contract-block"
            >
              <h3><b>01</b>基础信息<el-button v-if="contractPageMode === 'create'" class="module-title-action" type="primary" plain @click="openAiContractRecognition">AI合同识别服务</el-button></h3>
              <el-form label-position="top">
                <el-row :gutter="16">
                  <el-col :span="8">
                    <el-form-item label="业务类型">
                      <el-input :model-value="contractDraft.businessType || businessTypeDisplay(contractDraft.budget?.type)" disabled />
                    </el-form-item>
                  </el-col>
                  <el-col v-if="contractDraft.goodsSource === 'salesOrder'" :span="8">
                    <el-form-item label="订单创建方式">
                      <el-input :model-value="contractDraft.creationMethod || '合同和订单一起审核'" disabled />
                    </el-form-item>
                  </el-col>
                  <el-col :span="8">
                    <el-form-item label="合同签署主体">
                      <el-input :model-value="contractDraft.budget?.entity" disabled />
                    </el-form-item>
                  </el-col>
                  <el-col v-if="contractDraft.goodsSource !== 'salesOrder'" :span="8">
                    <el-form-item label="是否属于项目后返行单">
                      <el-input :model-value="contractDraft.budget?.projectFollowup ? '是' : '否'" disabled />
                    </el-form-item>
                  </el-col>
                  <el-col v-if="contractDraft.goodsSource !== 'salesOrder'" :span="8">
                    <el-form-item label="预算有效期">
                      <el-input :model-value="`${contractDraft.budget?.validDays || 60} 天`" disabled />
                    </el-form-item>
                  </el-col>
                  <el-col :span="8"><el-form-item label="客户"><el-input :model-value="contractDraft.goodsSource === 'salesOrder' ? contractDraft.enterprise : contractDraft.budget?.customer" disabled /></el-form-item></el-col>
                  <el-col v-if="contractDraft.type === 'purchase'" :span="8"><el-form-item label="供应商"><el-select v-model="contractDraft.enterprise" filterable :disabled="contractPurchaseSupplierLocked"><el-option v-for="supplier in contractPurchaseSupplierOptions" :key="supplier" :label="supplier" :value="supplier" /></el-select></el-form-item></el-col>
                  <el-col v-if="contractDraft.type === 'purchase'" :span="8"><el-form-item label="采购责任人"><el-select v-model="contractDraft.responsible" filterable :disabled="contractPurchaseOwnerLocked"><el-option v-for="owner in contractPurchaseOwnerOptions" :key="owner" :label="owner" :value="owner" /></el-select></el-form-item></el-col>
                  <el-col v-if="contractDraft.type !== 'purchase'" :span="8"><el-form-item label="责任人"><el-input :model-value="contractDraft.responsible || contractDraft.budget?.owner || '—'" disabled /></el-form-item></el-col>
                  <el-col v-if="contractDraft.goodsSource === 'salesOrder'" :span="8">
                    <el-form-item label="部门">
                      <el-input :model-value="contractDraft.department || '销售部'" disabled />
                    </el-form-item>
                  </el-col>
                  <el-col v-if="contractDraft.budget?.supplier && contractDraft.responsible" :span="8">
                    <el-form-item label="业务单元">
                      <el-input v-model="contractDraft.businessLine" disabled />
                    </el-form-item>
                  </el-col>
                  <el-col v-if="contractDraft.budget?.supplier && contractDraft.responsible" :span="8">
                    <el-form-item label="业务标签">
                      <div class="business-tag-list">
                        <el-tag v-for="tag in contractDraft.businessTags" :key="tag" type="primary" size="small" effect="light">{{ tag }}</el-tag>
                      </div>
                    </el-form-item>
                  </el-col>
                </el-row>
              </el-form>
            </section>
            <section id="contract-related-section" data-contract-module="contract-related-section" class="contract-block contract-related-group">
              <h3><b>02</b>关联单据</h3>
            <section class="contract-block budget-reference-block">
              <div class="linked-budget-summary contract-budget-title-summary">
                <div><span>预算单编号</span><el-link type="primary" :underline="false" @click="openBudgetFromContract">{{ contractDraft.budget?.code }}</el-link></div>
                <div><span>预算有效期（天）</span><strong>{{ contractDraft.budget?.validDays || 60 }}</strong></div>
                <div><span>预计销售收入</span><strong>¥356,000.00</strong></div>
                <div><span>预计采购成本</span><strong>¥299,000.00</strong></div>
                <div><span>预计毛利</span><strong>¥61,900.00</strong></div>
                <div><span>预期毛利率</span><strong :class="{ 'margin-rate-abnormal': isBudgetMarginRateAbnormal('17.39%') }">17.39%</strong><small v-if="isBudgetMarginRateAbnormal('17.39%')" class="margin-warning-tag">低于15%</small></div>
              </div>
            </section>
            <section
              class="contract-block budget-reference-block related-budget-details"
            >
              <el-collapse v-model="contractCreateBudgetPanels" class="budget-detail-accordion">
                <el-collapse-item name="budget-plan" class="budget-disclosure-item">
                  <template #title
                    ><div class="budget-disclosure-title">
                      <span>{{ contractCreateBudgetPanels.includes('budget-plan') ? '收起完整预算单信息' : '展开完整预算单信息' }}</span
                      ><small>计划信息（含附件与适用说明）、完整收益测算</small>
                    </div></template
                  >
                  <div class="split-panel contract-budget-plan">
                    <div>
                      <h4 class="contract-subtitle">计划信息</h4>
                      <el-form label-position="top" disabled>
                        <el-row :gutter="16">
                          <el-col :span="12"
                            ><el-form-item label="采购账期（天）"
                              ><div class="contract-readonly-value emphasized-day-value">
                                {{ contractDraft.billTime }} 天
                              </div></el-form-item
                          ></el-col>
                          <el-col :span="12"
                            ><el-form-item label="预计付款日期"
                              ><el-input
                                :model-value="
                                  contractDraft.paymentDate
                                " /></el-form-item
                          ></el-col>
                          <el-col :span="12"
                            ><el-form-item label="最长销售周期（天）"
                              ><div class="contract-readonly-value emphasized-day-value">45 天</div></el-form-item
                          ></el-col>
                          <el-col :span="12"
                            ><el-form-item label="市场环境说明"
                              ><el-input model-value="价格稳定" /></el-form-item
                          ></el-col>
                          <el-col :span="12"
                            ><el-form-item label="预计项目单毛利回补总额"
                              ><el-input model-value="¥0.00" /></el-form-item
                          ></el-col>
                          <el-col :span="24"
                            ><el-form-item label="利润说明"
                              ><el-input
                                model-value="价格及毛利测算依据预算单"
                                type="textarea"
                                :rows="2" /></el-form-item
                          ></el-col>
                        </el-row>
                      </el-form>
                      <div class="embedded-budget-attachments"><h5>附件（{{ budgetAttachmentExamples.length }}）</h5><div class="budget-file-list"><div v-for="file in budgetAttachmentExamples" :key="file.name" class="file-row"><Document /><div><b :title="file.name">{{ file.name }}</b><span>{{ file.size }} · 李然上传 · 演示附件</span></div><el-button link type="primary" @click="ElMessage.info('演示附件，尚未接入真实文件预览')">预览</el-button><el-button link @click="ElMessage.info('演示附件，暂无真实文件可下载')">下载</el-button></div></div></div>
                      <div v-if="contractDraft.budget?.marketEnvironment === '其他'" class="embedded-budget-note"><b>其他说明：</b>{{ contractDraft.budget?.otherDescription || '—' }}</div>
                    </div>
                    <div class="metrics">
                      <h4 class="contract-subtitle">收益测算</h4>
                      <div class="metric-grid">
                        <div
                          v-for="metric in metrics"
                          :key="metric.label"
                          :class="{ warning: metric.warning }"
                        >
                          <span>{{ metric.label }}</span
                          ><strong>{{ metric.value }}</strong
                          ><small v-if="metric.note">{{ metric.note }}</small>
                        </div>
                      </div>
                    </div>
                  </div>
                </el-collapse-item>
              </el-collapse>
            </section>
            </section>
            <section
              id="contract-list-section"
              data-contract-module="contract-list-section"
              class="contract-block contract-list-block"
            >
              <h3>
                <b>03</b
                >{{
                  contractDraft.type === "purchase" ? "采购清单" : "销售清单"
                }}
              </h3>
              <div v-if="contractDraft.type === 'purchase' && contractGoodsAlerts.length" class="contract-goods-alert-summary">
                <strong>{{ contractGoodsAlerts.length }}项普通提醒</strong>
                <button v-for="item in contractGoodsAlerts" :key="item" type="button" @click="ElMessage.info(item)">{{ item }}</button>
              </div>
              <GoodsDetailTabs ref="contractCreateGoodsTabs" :main-label="contractDraft.type === 'purchase' ? '采购清单' : '销售清单'">
              <el-table :data="goods" border size="small"
                ><el-table-column
                  prop="skuCode"
                  label="SKU编码"
                  width="170"
                  fixed="left"
                /><el-table-column
                  prop="spuName"
                  label="SPU名称"
                  min-width="160"
                  fixed="left"
                  show-overflow-tooltip><template #default="{ row }"><span class="goods-name-with-warning"><el-tag v-if="isLowFlowGoods(row)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag><span>{{ row.spuName }}</span></span></template></el-table-column><el-table-column
                  prop="skuName"
                  label="SKU名称"
                  min-width="210"
                  fixed="left"
                  show-overflow-tooltip /><el-table-column
                  prop="specModel"
                  label="配置说明"
                  min-width="150"
                  show-overflow-tooltip /><el-table-column
                  prop="budgetQuantity"
                  label="预算数量"
                  width="100"
                  align="right" /><el-table-column
                  v-if="contractDraft.type === 'purchase'"
                  prop="availableQuantity"
                  label="预算可用数量"
                  width="120"
                  align="right" /><el-table-column v-if="contractDraft.type === 'purchase'" prop="firstInboundDate" label="首批入库时间" width="130" /><el-table-column v-if="contractDraft.type === 'purchase'" prop="turnoverMonths" label="预计周转/月" width="115" align="right" /><el-table-column v-if="contractDraft.type === 'purchase'" prop="goodsStatus" label="商品状态" width="110"><template #default="{ row }"><el-tag v-if="row.goodsStatus === '低流速'" type="warning" effect="plain">低流速</el-tag><span v-else>{{ row.goodsStatus }}</span></template></el-table-column><el-table-column label="本次数量" width="150"
                  ><template #default="{ row }"
                    ><div class="goods-quantity-action"><el-input-number
                      v-model="row.purchaseQuantity"
                      :min="1"
                      :max="
                        contractDraft.type === 'purchase'
                          ? row.availableQuantity
                          : undefined
                      "
                      controls-position="right" /></div></template></el-table-column
                ><template v-if="contractDraft.type === 'purchase'"
                  ><el-table-column
                    prop="lastPurchasePrice"
                    label="上次采购单价"
                    width="115"
                    align="right" /><el-table-column
                    prop="purchaseAmount"
                    label="单台采购价"
                    width="110"
                    align="right" /></template
                ><template v-else
                  ><el-table-column
                    prop="limitPrice"
                    label="销售限价"
                    width="105"
                    align="right" /><el-table-column
                    prop="salePrice"
                    label="单台销售价"
                    width="110"
                    align="right" /></template
                ><el-table-column label="合计金额" width="125" align="right"
                  ><template #default="{ row }"
                    >¥{{
                      (
                        row.purchaseQuantity *
                        (contractDraft.type === "purchase"
                          ? row.purchaseAmount
                          : row.salePrice)
                      ).toLocaleString()
                    }}</template
                  ></el-table-column
                ><template v-if="contractDraft.type === 'purchase'"
                  ><el-table-column label="库存数量" width="95" align="right"
                    ><template #default="{ row }"><el-link type="primary" @click="contractCreateGoodsTabs?.openInventory(row)">{{ row.stock }}</el-link></template></el-table-column
                  ><el-table-column
                    prop="salePrice"
                    label="单台销售价（元）"
                    width="130"
                    align="right" /><el-table-column
                    prop="saleCycle"
                    label="预计销售周期（天）"
                    width="140" /><el-table-column
                    prop="safeAmount"
                    label="预提单台价保（元）"
                    width="140" /><el-table-column
                    prop="arriveDate"
                    label="预提价保到账日期"
                    width="140" /></template
                ><template v-else
                  ><el-table-column
                    prop="purchaseQuantity"
                    label="外采数量"
                    width="95" /><el-table-column label="当前商品库存量" width="125" align="right"
                    ><template #default="{ row }"><el-link type="primary" @click="contractCreateGoodsTabs?.openInventory(row)">{{ row.stock }}</el-link></template></el-table-column
                  ><el-table-column
                    prop="numberStockUsed"
                    label="使用库存商品数量"
                    width="140" /><el-table-column
                    prop="inPriceStockUsed"
                    label="库存商品单台成本价（元）"
                    width="180" /><el-table-column
                    prop="safeAmount"
                    label="预提单台价保（元）"
                    width="140" /><el-table-column
                    prop="arriveDate"
                    label="预提价保到账日期"
                    width="140" /></template
              ></el-table>
              <div class="goods-table-summary">
                <span>SKU种类：{{ goods.length }}</span>
                <span>合计数量：{{ goodsTotalQuantity }}</span>
                <span>合计金额：{{ formatContractMoney(contractTotals.total) }}</span>
              </div>
              </GoodsDetailTabs>
            </section>
            <section id="contract-content-section" data-contract-module="contract-content-section" class="contract-block contract-main-group">
              <h3><b>04</b>合同信息</h3>
              <section id="contract-info-section" class="contract-block contract-info-block">
              <el-form label-position="top"
                ><el-row :gutter="16">
                  <el-col :span="24"
                    ><el-form-item
                      label="合同情况"
                      required
                      class="contract-mode-form-item"
                      ><el-radio-group
                        v-model="contractDraft.contractMode"
                        class="contract-mode-cards"
                        ><el-radio label="generated"
                          ><strong>系统生成合同</strong
                          ><span
                            >填写合同条款后，由系统生成合同文件</span
                          ></el-radio
                        ><el-radio label="upload"
                          ><strong>上传合同</strong
                          ><span>填写合同编号并上传已有合同文件</span></el-radio
                        ><el-radio label="framework"
                          ><strong>适用框架协议</strong
                          ><span
                            >选择框架协议，仅上传订单证明文件</span
                          ></el-radio
                        ></el-radio-group
                      ></el-form-item
                    ></el-col
                  >
                  <el-col
                    v-if="contractDraft.contractMode === 'framework'"
                    :span="24"
                    class="contract-field-group-title"
                    >合同文件</el-col
                  >
                  <el-col
                    v-if="contractDraft.contractMode === 'framework'"
                    :span="8"
                    ><el-form-item label="框架协议编号"
                      ><div class="framework-agreement-selector" @click="openFrameworkAgreementDialog">
                        <el-input :model-value="contractDraft.frameworkCode" readonly placeholder="请选择框架协议" />
                        <el-button type="primary" plain>选择</el-button>
                      </div></el-form-item
                  ></el-col>
                  <el-col
                    v-if="contractDraft.contractMode === 'framework'"
                    :span="8"
                    ><el-form-item label="框架协议附件"
                      ><el-link type="primary"
                        >框架协议正文-KJXY-2026-0086.pdf</el-link
                      ></el-form-item
                    ></el-col
                  >
                  <el-col
                    v-if="contractDraft.contractMode === 'framework'"
                    :span="8"
                    ><el-form-item label="订单证明文件"
                      ><div class="framework-proof-file-field">
                        <el-upload action="#" :auto-upload="false" :show-file-list="false" :limit="10" :on-change="handleOrderProofUpload"><el-button class="compact-upload-trigger" type="primary" link :icon="Upload">上传订单证明文件</el-button></el-upload>
                        <span>上限10个，最大100MB/个</span>
                      </div></el-form-item
                    ></el-col
                  >
                   <el-col v-if="contractDraft.contractMode !== 'framework' || contractDraft.type === 'purchase'" :span="24" class="contract-field-group-title"
                     >金额与结算</el-col
                  ><template v-if="contractDraft.contractMode !== 'framework'"
                    ><el-col :span="8" class="primary-amount-field"
                      ><el-form-item label="合同总金额（含税）"><el-input :model-value="formatContractMoney(contractTotals.total)" disabled /></el-form-item></el-col
                    ><el-col :span="8" class="primary-amount-field"
                      ><el-form-item label="合同总金额（不含税）"><el-input :model-value="formatContractMoney(contractTotals.net)" disabled /></el-form-item></el-col
                    ><el-col :span="8" class="primary-amount-field"
                      ><el-form-item label="合同税额"><el-input :model-value="formatContractMoney(contractTotals.tax)" disabled /></el-form-item></el-col
                  ></template
                  ><el-col
                    v-if="contractDraft.contractMode !== 'framework'"
                    :span="8"
                    ><el-form-item label="合同税率情况"
                      ><el-select v-model="contractDraft.taxRate"
                        ><el-option
                          v-for="rate in 20"
                          :key="rate"
                          :label="`${rate}%`"
                          :value="`${rate}%`" /></el-select></el-form-item
                  ></el-col>
                  <el-col v-if="contractDraft.contractMode === 'framework' && contractDraft.type === 'purchase'" :span="8"
                    ><el-form-item :label="contractDraft.type === 'purchase' ? '采购账期（天）' : '销售账期（天）'"
                      ><el-input-number v-model="contractDraft.billTime" :min="0" :max="9999" :controls="false" /></el-form-item
                  ></el-col>
                  <el-col v-if="contractDraft.contractMode !== 'framework' || contractDraft.type === 'purchase'" :span="8"
                    ><el-form-item
                          label="付款方式"
                      ><el-select v-model="contractDraft.payWay"
                        ><el-option
                          label="货到付款"
                          value="货到付款" /><el-option
                          label="款到发货"
                          value="款到发货" /><el-option
                          label="分阶段付款"
                          value="分阶段付款" /></el-select></el-form-item
                   ></el-col>
                   <template v-if="contractDraft.type === 'purchase' && contractDraft.contractMode === 'generated'">
                     <el-col :span="24" class="contract-long-field"><PurchaseContractInfoFields :model="contractDraft" section="settlement" :amount="formatContractMoney(contractTotals.total)" @select-warehouse="selectPurchaseContractWarehouse" /></el-col>
                   </template>
                   <template v-if="contractDraft.type === 'sale' && contractDraft.contractMode === 'generated'">
                     <el-col :span="24" class="contract-long-field"><SaleContractInfoFields :model="contractDraft" section="settlement" :amount="formatContractMoney(contractTotals.total)" /></el-col>
                   </template>
                   <template
                    v-if="
                      contractDraft.type === 'purchase' &&
                      contractDraft.contractMode === 'generated'
                    "
                     ><el-col :span="24" class="contract-field-group-title"
                       >交付与履约</el-col
                     ><el-col :span="24"><PurchaseContractInfoFields :model="contractDraft" section="delivery" :amount="formatContractMoney(contractTotals.total)" @select-warehouse="selectPurchaseContractWarehouse" /></el-col
                  ></template>
                  <template
                    v-if="
                      contractDraft.type === 'sale' &&
                      contractDraft.contractMode === 'generated'
                    "
                     ><el-col :span="24" class="contract-field-group-title"
                       >交付与履约</el-col
                     ><el-col :span="24"><SaleContractInfoFields :model="contractDraft" section="delivery" :amount="formatContractMoney(contractTotals.total)" @add-address="addContractShippingAddress('contract')" @remove-address="removeContractShippingAddress('contract', $event)" /></el-col
                    ></template
                  ><template v-if="contractDraft.contractMode !== 'framework'"
                    ><el-col :span="24" class="contract-field-group-title"
                      >用印信息</el-col
                    ><el-col :span="8"
                      ><el-form-item label="用印方式"
                        ><el-select v-model="contractDraft.printingMethod"
                          ><el-option
                            label="电子用印"
                            value="电子用印" /><el-option
                            label="线下用印"
                            value="线下用印" /></el-select></el-form-item></el-col
                    ><el-col :span="8"
                        ><el-form-item label="用印情况"
                          ><el-select v-model="contractDraft.printingSituation"
                            ><el-option
                              label="双方用印"
                              value="双方用印" /><el-option
                              label="我方用印"
                              value="我方用印" /><el-option
                              label="对方用印"
                              value="对方用印" /></el-select></el-form-item></el-col
                      ><el-col :span="8"
                        ><el-form-item label="印章需求"
                          ><el-select v-model="contractDraft.sealRequirements" placeholder="请选择印章需求"><el-option label="合同专用章" value="合同专用章" /><el-option label="公章" value="公章" /><el-option label="其他" value="其他" /></el-select></el-form-item></el-col
                      ><el-col v-if="contractDraft.sealRequirements === '其他'" :span="8"
                        ><el-form-item label="其他用印说明"
                          ><el-input v-model="contractDraft.otherSealRemark" placeholder="请输入其他用印说明" /></el-form-item></el-col
                      ><el-col :span="24" class="contract-switch-pair"
                        ><div><el-form-item label="审批后自动用印"
                          ><el-switch v-model="contractDraft.autoSeal" /></el-form-item></div
                        ><div><el-form-item label="是否需要邮寄"
                          ><el-switch v-model="contractDraft.needMail" /></el-form-item></div></el-col
                      ><el-col :span="12"
                        ><el-form-item label="收件人信息"
                          ><el-input
                            v-model="contractDraft.receiveInfo"
                            :disabled="!contractDraft.needMail"
                            placeholder="请输入收件人、电话及地址" /></el-form-item></el-col
                  ></template>
                   </el-row
              ></el-form>
              <div
                v-if="contractDraft.contractMode === 'generated'"
                class="contract-operation-module"
              >
                <div class="contract-field-group-title">合同文件</div>
                <div class="generate-contract-action contract-info-generate-action">
                  <div class="contract-generate-field-label">合同文件生成</div>
                  <div class="contract-generate-field-content">
                    <el-button type="primary" @click="generateContractFile">{{ contractWorkingFiles.some(file => file.source === 'generated') ? "重新生成合同" : "生成合同" }}</el-button>
                    <span>根据以上合同信息生成模板文件，并自动加入合同文件列表</span>
                  </div>
                </div>
              </div>
            </section>
            <section
              id="contract-files-section"
              class="contract-block contract-files-block"
            >
              <div class="contract-file-section-heading">
                <h4 v-if="contractDraft.contractMode === 'upload'" class="contract-content-subtitle">合同文件</h4>
                <div v-if="contractDraft.contractMode === 'framework'" class="contract-file-tertiary-label">订单证明文件</div>
              </div>
              <el-form
                v-if="contractDraft.contractMode === 'upload'"
                label-position="top"
                class="upload-contract-code"
                ><el-form-item label="合同编号" required
                  ><div class="contract-code-action">
                    <el-input
                      v-model="contractDraft.contractCode"
                      placeholder="请输入合同编号"
                    /><el-button @click="generatePrototypeContractCode"
                      >生成合同编号</el-button
                    >
                  </div></el-form-item
                ></el-form
              >
              <div
                v-if="
                  workingContractFiles.some(
                    (file) => file.companyTemplate === '识别中',
                  )
                "
                class="contract-local-status"
              >
                <InfoFilled /><span
                  >AI正在逐份识别合同文件，识别完成后将在对应文件行更新结果。</span
                >
              </div>
              <div v-if="contractDraft.contractMode === 'upload' || contractDraft.contractMode === 'generated'" class="contract-file-table-toolbar">
                <el-upload action="#" :auto-upload="false" :show-file-list="false" :limit="10" :on-change="handleContractFileUpload"><el-button class="compact-upload-trigger" type="primary" link :icon="Upload">上传附件</el-button></el-upload>
                <span>上限10个，最大100MB/个</span>
              </div>
              <el-table
                :data="workingContractFiles"
                border
                size="small"
                class="contract-file-table"
                :empty-text="
                  contractDraft.contractMode === 'generated'
                    ? '生成或上传合同后，文件将在这里展示'
                    : '暂未上传文件'
                "
              >
                <el-table-column label="文件名" min-width="250"
                  ><template #default="{ row }"
                    ><el-link
                      type="primary"
                      @click="previewContractFile(row)"
                      >{{ row.name }}</el-link
                    ><el-dropdown trigger="click"
                      ><el-button
                        link
                        type="primary"
                        class="file-download-trigger"
                        ><ArrowDown /></el-button
                      ><template #dropdown
                        ><el-dropdown-menu
                          ><el-dropdown-item>预览文件</el-dropdown-item
                          ><el-dropdown-item
                            >下载文件</el-dropdown-item
                          ></el-dropdown-menu
                        ></template
                      ></el-dropdown
                    ></template
                  ></el-table-column
                >
                <el-table-column prop="size" label="大小" width="90" />
                <el-table-column
                  v-if="contractDraft.contractMode !== 'framework'"
                  prop="companyTemplate"
                  label="是否公司模板"
                  width="130"
                  ><template #default="{ row }"
                    ><el-tag
                      :type="
                        row.companyTemplate === '是'
                          ? 'success'
                          : row.companyTemplate === '识别中'
                            ? 'warning'
                            : 'info'
                      "
                      >{{ row.companyTemplate }}</el-tag
                    ></template
                  ></el-table-column
                >
                <el-table-column
                  v-if="contractDraft.contractMode === 'upload'"
                  prop="sealConfigured"
                  label="是否配置印章"
                  width="125"
                  ><template #default="{ row }"
                    ><el-tag :type="row.sealConfigured ? 'success' : 'info'">{{
                      row.sealConfigured ? "是" : "否"
                    }}</el-tag></template
                  ></el-table-column
                >
                <el-table-column
                  v-if="contractDraft.contractMode === 'upload'"
                  prop="sealCount"
                  label="配置印章数量"
                  width="125"
                  align="center"
                />
                <el-table-column
                  v-if="contractDraft.type === 'sale' && contractDraft.contractMode !== 'framework'"
                  prop="counterpartySealed"
                  label="对方已用印"
                  width="110"
                />
                <el-table-column label="操作" width="145"
                  ><template #default="{ row }"
                    ><el-button
                      v-if="contractDraft.contractMode === 'upload'"
                      link
                      type="primary"
                      @click="configureSeal(row)"
                      >配置印章</el-button
                    ><el-button
                      link
                      type="danger"
                      @click="removeContractFile(row)"
                      >删除</el-button
                    ></template
                  ></el-table-column
                >
              </el-table>
              <div class="contract-other-module">
                <div class="contract-field-group-title">附件与说明</div>
                <el-form label-position="top"><el-form-item label="备注"><el-input v-if="contractDraft.type === 'purchase'" v-model="contractDraft.remark" type="textarea" :rows="3" maxlength="500" show-word-limit resize="none" placeholder="请输入备注（选填）" /><el-input v-else v-model="contractDraft.remark" placeholder="请输入备注（选填）" /></el-form-item></el-form>
                <div v-if="contractDraft.contractMode !== 'framework'" class="contract-supporting-files">
                  <div class="supporting-file-heading"><strong>附件</strong></div>
                  <div class="supporting-file-upload-row"><el-upload action="#" :auto-upload="false" :show-file-list="false" :limit="10" :on-change="handleContractOtherAttachmentUpload"><el-button class="compact-upload-trigger" type="primary" link :icon="Upload">上传附件</el-button></el-upload><span>上限10个，最大100MB/个</span></div>
                  <div v-if="contractOtherFiles.length" class="supporting-file-list"><div v-for="file in contractOtherFiles" :key="file.uid || file.name" class="supporting-file-row"><Document /><span :title="file.name">{{ file.name }}</span><small>{{ file.size }}</small><el-button link type="primary" @click="previewContractFile(file)">预览</el-button><el-button link type="danger" @click="removeContractOtherFile(file)">删除</el-button></div></div>
                  <div v-else class="supporting-file-empty">暂未上传附件</div>
                </div>
              </div>
            </section>
            </section>
            <section
              v-if="contractDraft.type === 'purchase' || (contractDraft.type === 'sale' && contractDraft.contractMode !== 'framework')"
              id="contract-task-section"
              data-contract-module="contract-task-section"
              class="contract-block downstream-task-block"
            >
              <h3><b>05</b>后续任务</h3>
              <el-tabs v-if="contractDraft.type === 'purchase'" v-model="downstreamTaskTab"
                ><el-tab-pane
                  :label="`创建采购订单（${purchaseOrderTasks.length}）`"
                  name="purchaseOrder"
                  ><div class="task-tab-toolbar">
                    <span
                      >合同审批通过后自动执行创单任务</span
                    ><el-button type="primary" :icon="Plus"
                      >新增采购订单任务</el-button
                    >
                  </div>
                  <el-table :data="purchaseOrderTasks" border size="small"
                    ><el-table-column label="操作" width="120" fixed="left"
                      ><template #default
                        ><el-button link type="primary">编辑</el-button
                        ><el-button link type="danger"
                          >删除</el-button
                        ></template
                      ></el-table-column
                    ><el-table-column prop="status" label="任务状态" width="100"
                      ><template #default="{ row }"
                        ><el-tag
                          :type="
                            row.status === '待执行' ? 'warning' : 'success'
                          "
                          >{{ row.status }}</el-tag
                        ></template
                      ></el-table-column
                    ><el-table-column
                      prop="orderCode"
                      label="订单号（执行后才有）"
                      min-width="175" /><el-table-column
                      prop="modifier"
                      label="最后修改人"
                      width="105" /><el-table-column
                      prop="modifiedAt"
                      label="最后修改时间"
                      width="165" /><el-table-column
                      prop="spu"
                      label="采购SPU"
                      min-width="170"
                      show-overflow-tooltip /><el-table-column
                      prop="skuCode"
                      label="SKU编码"
                      width="160" /><el-table-column
                      prop="sku"
                      label="采购SKU"
                      min-width="210"
                      show-overflow-tooltip /><el-table-column
                      prop="price"
                      label="单台采购价"
                      width="115"
                      align="right" /><el-table-column
                      prop="quantity"
                      label="采购数量"
                      width="100"
                      align="right" /><el-table-column
                      prop="warehouse"
                      label="入库仓库"
                      min-width="140" /></el-table></el-tab-pane
              ></el-tabs>
              <div v-else class="sale-order-auto-task">
                <strong>销售订单生成</strong>
                <el-switch
                  v-model="contractDraft.autoCreateSaleOrder"
                />
              </div>
            </section>
            <section
              v-if="
                contractDraft.type === 'purchase' &&
                contractRelatedOrders.length
              "
              class="contract-block related-order-block"
            >
              <h3><b>06</b>关联采购订单信息</h3>
              <el-table
                :data="contractRelatedOrders"
                border
                size="small"
                empty-text="当前合同暂未关联采购订单"
                ><el-table-column
                  prop="code"
                  label="订单编号"
                  min-width="170"
                ><template #default="{ row }"><el-link type="primary" :underline="false" @click="openOrderDetail(row, 'purchase')">{{ row.code }}</el-link></template></el-table-column><el-table-column
                  prop="type"
                  label="订单类型"
                  width="110"
                /><el-table-column
                  prop="createMode"
                  label="创建订单方式"
                  width="130"
                /><el-table-column
                  prop="enterprise"
                  label="供应商"
                  min-width="180"
                /><el-table-column
                  prop="amount"
                  label="订单金额"
                  width="130"
                  align="right"
                /><el-table-column
                  prop="status"
                  label="订单状态"
                  width="100"
                /><el-table-column
                  prop="created"
                  label="创建时间"
                  width="160"
                /></el-table
              >
            </section>
          </div>
          <div class="bottom-actions">
            <el-button @click="requestClose(activeTab)">取消</el-button
            ><el-button @click="savePendingContract">保存草稿</el-button
            ><el-button type="primary" @click="submitContract"
              >提交审批</el-button
            >
          </div>
        </div>
        <aside :class="['contract-side-directory', { collapsed: contractWorkbenchCollapsed }]">
          <button class="workbench-boundary-toggle" :title="contractWorkbenchCollapsed ? '展开右侧工作台' : '收起右侧工作台'" @click="contractWorkbenchCollapsed = !contractWorkbenchCollapsed">
            <span>{{ contractWorkbenchCollapsed ? '‹' : '›' }}</span><em v-if="contractWorkbenchCollapsed">2</em>
          </button>
          <div class="contract-side-scroll">
          <section v-show="!contractWorkbenchCollapsed" class="flow-revenue-summary contract-key-indicators">
            <header><strong>关键指标</strong><span>当前{{ contractDraft.type === 'purchase' ? '采购' : '销售' }}合同</span></header>
            <div><span>{{ contractDraft.contractMode === 'framework' ? (contractDraft.type === 'purchase' ? '采购清单金额' : '销售清单金额') : '合同总金额（含税）' }}</span><strong>{{ formatContractMoney(contractTotals.total) }}</strong></div>
            <div v-if="contractDraft.type === 'purchase' || contractDraft.contractMode !== 'framework'" class="contract-term-metric"><span>{{ contractDraft.type === 'purchase' ? '采购账期' : '销售账期' }}</span><strong class="contract-term-chip"><b>{{ contractDraft.billTime ?? '—' }}</b><small v-if="contractDraft.billTime !== null && contractDraft.billTime !== undefined && contractDraft.billTime !== ''">天</small></strong></div>
            <div><span>预计毛利</span><strong>{{ metrics.find(item => item.label === '预计毛利')?.value || '—' }}</strong></div>
            <div><span>预期毛利率</span><strong :class="{ 'margin-rate-abnormal': metrics.find(item => item.label === '预期毛利率')?.warning }">{{ metrics.find(item => item.label === '预期毛利率')?.value || '—' }}</strong><small v-if="metrics.find(item => item.label === '预期毛利率')?.warning" class="margin-warning-tag">低于15%</small></div>
            <div><span>低流速商品种类</span><strong>{{ slowSkuCount }} 种</strong></div>
          </section>
          <section v-show="!contractWorkbenchCollapsed" class="flow-navigation-card">
            <div class="flow-control-toggle"><List /><span>模块导航</span></div>
            <button
              v-for="item in contractModules"
              :key="item.id"
              :class="[
                'flow-control-item',
                { active: item.id === currentContractModule },
              ]"
              @click="jumpToContractModule(item.id)"
            >
              <span>{{ item.order }}</span
              ><b>{{ item.label }}</b
              >
            </button>
          </section>
          <div v-show="!contractWorkbenchCollapsed" class="flow-status-reminders contract-status-reminders">
            <div><b>风险与提醒</b><span>{{ contractDraft.type === 'purchase' ? '2项风险' : '2项风险 · 1项提醒' }}</span></div>
            <template v-if="contractDraft.type === 'purchase'">
              <button class="risk-item risk-critical"><span>供应商状态</span><strong class="risk-status-tag">黑名单</strong></button>
              <button class="risk-item risk-critical risk-amount"><span>已付款超期未入库金额</span><strong class="risk-value">¥120,000.00</strong></button>
            </template>
            <template v-else>
              <button class="risk-item risk-critical"><span>客户状态</span><strong class="risk-status-tag">黑名单</strong></button>
              <button class="risk-item risk-critical risk-amount"><span>客户预付超期</span><strong class="risk-value">¥80,000.00</strong></button>
              <button class="risk-item risk-normal"><span>合同文件及印章配置待确认</span><strong class="reminder-status-tag">待确认</strong></button>
            </template>
          </div></div>
        </aside>
      </section></Teleport
    >
    <el-dialog v-model="frameworkAgreementVisible" title="选择框架协议" width="620px" append-to-body :close-on-click-modal="false">
      <div class="legacy-dialog-placeholder"><InfoFilled /><strong>选择框架协议与原逻辑一致</strong><span>原有框架协议选择弹窗直接沿用，本次原型不调整弹窗内容及选择规则。</span></div>
      <template #footer><el-button type="primary" @click="frameworkAgreementVisible = false">我知道了</el-button></template>
    </el-dialog>
    <el-dialog
      v-model="contractArchiveVisible"
      title="合同归档"
      width="860px"
      :close-on-click-modal="false"
      ><el-tabs
        v-model="contractArchiveForm.type"
        @tab-change="handleArchiveTypeChange"
        ><el-tab-pane
          v-for="item in contractArchiveTypes"
          :key="item.value"
          :label="item.label"
          :name="item.value" /></el-tabs
      ><el-form label-position="top"
        ><el-row :gutter="16"
          ><el-col :span="8"
            ><el-form-item label="当前状态"
              ><el-tag
                :type="
                  contractArchiveForm.status === '已归档' ? 'success' : 'info'
                "
                >{{ contractArchiveForm.status }}</el-tag
              ></el-form-item
            ></el-col
          ><el-col :span="8"
            ><el-form-item label="归档状态"
              ><el-select v-model="contractArchiveForm.status"
                ><el-option label="待归档" value="待归档" /><el-option
                  label="已归档"
                  value="已归档" /></el-select></el-form-item></el-col
          ><el-col :span="8"
            ><el-form-item label="经办人"
              ><el-input
                v-model="contractArchiveForm.operator" /></el-form-item></el-col
          ><el-col :span="12"
            ><el-form-item label="归档日期"
              ><el-date-picker
                v-model="contractArchiveForm.date"
                type="date"
                value-format="YYYY-MM-DD" /></el-form-item></el-col
          ><el-col v-if="isScanArchiveType" :span="12"
            ><el-form-item label="归档附件"
              ><div class="archive-file-action">
                <el-link v-if="contractArchiveForm.attachment" type="primary">{{
                  contractArchiveForm.attachment
                }}</el-link
                ><el-upload
                  action="#"
                  :auto-upload="false"
                  :show-file-list="false"
                  :on-change="handleArchiveFileChange"
                  ><el-button>{{
                    contractArchiveForm.attachment ? "替换扫描件" : "上传扫描件"
                  }}</el-button></el-upload
                >
              </div></el-form-item
            ></el-col
          ><el-col :span="24"
            ><el-form-item label="备注"
              ><el-input
                v-model="contractArchiveForm.remark"
                type="textarea"
                :rows="3" /></el-form-item></el-col></el-row
      ></el-form>
      <div class="archive-history-title">
        历史归档记录 <span>共 {{ currentArchiveHistory.length }} 条</span>
      </div>
      <el-table
        :data="currentArchiveHistory"
        border
        size="small"
        max-height="230"
        empty-text="暂无历史归档记录"
        ><el-table-column
          prop="time"
          label="归档时间"
          width="165" /><el-table-column
          prop="operator"
          label="操作人"
          width="110" /><el-table-column label="附件" min-width="220"
          ><template #default="{ row }"
            ><el-link
              v-if="row.attachment && row.attachment !== '-'"
              type="primary"
              >{{ row.attachment }}</el-link
            ><span v-else>-</span></template
          ></el-table-column
        ><el-table-column
          prop="remark"
          label="备注"
          min-width="190"
          show-overflow-tooltip /></el-table
      ><template #footer
        ><el-button @click="contractArchiveVisible = false">取消</el-button
        ><el-button type="primary" @click="submitContractArchive"
          >保存归档信息</el-button
        ></template
      ></el-dialog
    >
    <Teleport to="body"
      ><section
        v-if="activeOrderPage"
        :class="[
          'document-page',
          'order-edit-page',
          {
            'order-audit-page': activeOrderPage.orderPageMode === 'audit',
            'order-detail-page': activeOrderPage.orderPageMode === 'detail',
            'purchase-order-detail-template': activeOrderPage.orderPageMode === 'detail' && orderDraft.type === 'purchase',
            'workbench-collapsed': orderWorkbenchCollapsed,
          },
        ]"
      >
        <header
          :class="[
            'document-header',
            {
              'contract-detail-summary-header': orderPageReadonly,
              'contract-approval-header': activeOrderPage.orderPageMode === 'audit',
            },
          ]"
        >
          <div class="title-block">
            <div v-if="orderPageReadonly" class="eyebrow order-summary-eyebrow">
              <span>{{ orderBusinessTypeDisplay }}</span>
            </div>
            <h1>
              {{
                activeOrderPage.orderPageMode === "audit"
                  ? `${orderDraft.typeLabel}审批`
                  : activeOrderPage.orderPageMode === "detail"
                    ? orderDraft.orderCode
                  : activeOrderPage.orderPageMode === "edit"
                    ? `编辑${orderDraft.typeLabel}`
                    : `新建${orderDraft.typeLabel}`
              }}
              <el-tag
                v-if="orderPageReadonly"
                :type="activeOrderPage.orderPageMode === 'audit' ? 'warning' : 'success'"
                size="small"
              >{{ activeOrderPage.data.status || (activeOrderPage.orderPageMode === 'audit' ? '审批中' : '待履约') }}</el-tag>
            </h1>
            <p v-if="orderPageReadonly" class="document-meta order-detail-meta">
              <span v-if="activeOrderPage.orderPageMode === 'audit'">订单编号：{{ orderDraft.orderCode }}</span>
              <span>{{ orderDraft.partyLabel }}：<el-link type="primary" @click="openSupplierDetail(orderDraft.partyName, orderDraft.type === 'purchase' ? 'supplier' : 'customer')">{{ orderDraft.partyName || '—' }}</el-link></span>
              <span>{{ orderDraft.ownerLabel }}：<el-link type="primary" :underline="false" @click="openOwnerDetail(orderDraft.ownerName)">{{ orderDraft.ownerName || '—' }}</el-link></span>
              <span>创建订单方式：{{ orderCreationMethodDisplay }}</span>
              <span>单据来源：{{ orderDraft.documentSource || '—' }}</span>
              <span>制单人：{{ orderDraft.creator || activeOrderPage.data.creator || '—' }}</span>
              <span>制单时间：{{ activeOrderPage.data.created || activeOrderPage.data.submittedAt || '—' }}</span>
              <span v-if="!(orderDraft.type === 'purchase' && activeOrderPage.orderPageMode === 'detail')">最后更新：{{ activeOrderPage.data.updated || activeOrderPage.data.submittedAt || activeOrderPage.data.created || '—' }}</span>
            </p>
            <el-button v-if="orderDetailCanModify && !orderDetailEditing" type="primary" plain @click="startOrderDetailModification">修改</el-button>
            <div v-if="orderPageReadonly" class="order-header-summary">
              <div><span>{{ orderDraft.type === 'purchase' ? '合计金额' : '订单总额' }}</span><strong>¥{{ orderTotalAmount.toLocaleString() }}</strong></div>
              <div class="contract-term-metric"><span>{{ orderDraft.type === 'purchase' ? '采购账期' : '销售账期' }}</span><strong class="contract-term-chip"><b>{{ orderDraft.billTime ?? '—' }}</b><small v-if="orderDraft.billTime !== null && orderDraft.billTime !== undefined && orderDraft.billTime !== ''">天</small></strong></div>
            </div>
            <p v-else-if="activeOrderPage.orderPageMode === 'edit'" class="document-meta order-detail-meta">
              <span>制单人：{{ orderDraft.creator || '—' }}</span>
              <span>制单时间：{{ activeOrderPage.data.created || orderDraft.createdAt || '—' }}</span>
            </p>
            <p v-else>
              {{
                orderPageReadonly
                  ? `${orderDraft.partyLabel}：${orderDraft.partyName}　｜　${orderDraft.ownerLabel}：${orderDraft.ownerName}`
                  : "先选择业务类型，系统将自动匹配可用的创建方式和关联单据"
              }}
            </p>
          </div>
        </header>
        <div class="approval-page-main">
        <div
          ref="orderScrollArea"
          class="document-scroll order-document-scroll"
          @scroll="updateOrderCurrentModule"
        >
          <article id="order-basic" class="section-card">
            <SectionTitle number="01" title="基础信息" /><el-form label-position="top"
             ><div class="subsection-heading">业务归属</div>
              <p v-if="!orderPageReadonly" class="order-auto-source-tip">选择关联预算单、合同、{{ orderDraft.partyLabel }}及{{ orderDraft.ownerLabel }}后，系统自动带出组织和结算信息；业务标签允许按实际业务调整，具体取值沿用正式逻辑。</p>
              <el-row :gutter="16" class="order-field-grid"
                 ><el-col :span="6"><el-form-item label="业务类型" required
                    ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderBusinessTypeDisplay }}</div
                    ><el-cascader v-if="!orderPageReadonly" v-model="orderBusinessPath" :disabled="orderFieldLocked('businessType')" :options="orderBusinessTypeCascaderOptions" :props="{ expandTrigger: 'hover' }" separator=" / " :show-all-levels="true" @change="handleOrderBusinessTypeChange" /></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="创建订单方式" required
                    ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderCreationMethodDisplay }}</div><el-select v-else v-model="orderDraft.creationMethod" :disabled="orderFieldLocked('creationMethod')" placeholder="请先选择业务类型" @change="handleOrderCreationMethodChange"
                      ><el-option v-for="item in orderCreationMethodOptions" :key="item.value" :label="item.label" :value="item.value" /></el-select></el-form-item></el-col
                 ><el-col v-if="showOrderBudget" :span="6"
                   ><el-form-item label="关联预算单" :required="['budget_later', 'budget_no_contract'].includes(orderDraft.creationMethod)" :error="orderValidationTriggered && ['budget_later', 'budget_no_contract'].includes(orderDraft.creationMethod) && !orderDraft.budgetCode ? '请选择关联预算单' : ''"
                     ><el-link v-if="orderPageReadonly && orderDraft.budgetCode" :underline="false" class="order-readonly-value link-value document-field-link" @click="openOrderBudgetDetail">{{ orderDraft.budgetCode }}</el-link><div v-else class="linked-document-control"><div v-if="orderDraft.budgetCode" class="selected-document-link-control"><button type="button" class="document-link-button" @click="openOrderBudgetDetail">{{ orderDraft.budgetCode }}</button><el-button :disabled="orderFieldLocked('budgetCode')" link aria-label="清除关联预算单" @click="orderDraft.budgetCode = ''; handleOrderContextChange('预算单')"><Close /></el-button></div><el-select v-else v-model="orderDraft.budgetCode" :disabled="orderFieldLocked('budgetCode')" filterable placeholder="请选择预算单编号" @change="handleOrderContextChange('预算单')"><el-option v-for="item in budgets" :key="item.code" :label="item.code" :value="item.code" /></el-select></div></el-form-item></el-col
                 ><el-col v-if="showOrderContract" :span="6"><el-form-item label="关联合同" :required="orderDraft.creationMethod === 'contract'" :error="orderValidationTriggered && orderDraft.creationMethod === 'contract' && !orderDraft.contractCode ? '请选择或输入已生效合同' : ''"
                     ><el-link v-if="orderPageReadonly && orderDraft.contractCode" type="primary" :underline="false" class="order-readonly-value link-value document-field-link" @click="openOrderContractDetail">{{ orderDraft.contractCode }}</el-link><div v-else class="linked-document-control"><div v-if="orderDraft.contractCode" class="selected-document-link-control"><button type="button" class="document-link-button" @click="openOrderContractDetail">{{ orderDraft.contractCode }}</button><el-button :disabled="orderFieldLocked('contractCode')" link aria-label="清除关联合同" @click="orderDraft.contractCode = ''"><Close /></el-button></div><el-select v-else v-model="orderDraft.contractCode" :disabled="orderFieldLocked('contractCode')" filterable allow-create default-first-option placeholder="请输入或选择已生效合同"><el-option v-for="item in orderContractOptions" :key="item.code" :label="item.code" :value="item.code" /></el-select></div></el-form-item></el-col
                 ><el-col :span="6"><el-form-item :label="orderDraft.partyLabel" required :error="orderValidationTriggered && !orderDraft.partyName ? `请选择${orderDraft.partyLabel}` : ''"
                   ><el-link v-if="orderPageReadonly" type="primary" :underline="false" class="order-readonly-value link-value document-field-link" @click="openSupplierDetail(orderDraft.partyName, orderDraft.type === 'purchase' ? 'supplier' : 'customer')">{{ orderDraft.partyName }}</el-link
                   ><div v-else class="linked-document-control"><el-select v-model="orderDraft.partyName" :disabled="orderFieldLocked('partyName')" class="party-name-select" :placeholder="orderDraft.type === 'purchase' ? '请选择供应商' : '请选择客户'" @change="handleOrderPartyChange"><template #label="{ label }"><el-link type="primary" :underline="false" class="selected-party-option-link" @mousedown.stop @click.stop="openSupplierDetail(orderDraft.partyName, orderDraft.type === 'purchase' ? 'supplier' : 'customer')">{{ label }}</el-link></template><template v-if="orderDraft.type === 'sale'"><el-option label="成都星海科技有限公司" value="成都星海科技有限公司" /><el-option label="重庆恒信贸易有限公司" value="重庆恒信贸易有限公司" /><el-option label="成都启航科技有限公司" value="成都启航科技有限公司" /></template><template v-else><el-option label="四川智联商贸有限公司" value="四川智联商贸有限公司" /><el-option label="成都云帆数码有限公司" value="成都云帆数码有限公司" /></template></el-select></div></el-form-item></el-col
                ><el-col :span="6"><el-form-item :label="orderDraft.ownerLabel" required :error="orderValidationTriggered && !orderDraft.ownerName ? `请选择${orderDraft.ownerLabel}` : ''"
                  ><el-link v-if="orderPageReadonly" type="primary" :underline="false" class="order-readonly-value link-value document-field-link" @click="openOwnerDetail(orderDraft.ownerName)">{{ orderDraft.ownerName }}</el-link
                  ><div v-else class="linked-document-control"><el-select v-model="orderDraft.ownerName" :disabled="orderFieldLocked('ownerName')" :placeholder="orderDraft.type === 'purchase' ? '请选择责任人' : '请选择业务员'" @change="handleOrderContextChange(orderDraft.ownerLabel)"><el-option label="张晨" value="张晨" /><el-option label="李然" value="李然" /><el-option label="周敏" value="周敏" /><el-option label="王芳" value="王芳" /></el-select></div></el-form-item></el-col
                ><el-col v-if="orderDraft.type === 'purchase'" :span="6"><el-form-item label="采购业务员"><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.purchaseSalesman || '—' }}</div><el-select v-else v-model="orderDraft.purchaseSalesman"><el-option label="张晨" value="张晨" /><el-option label="李然" value="李然" /><el-option label="周敏" value="周敏" /></el-select></el-form-item></el-col
                ><el-col v-if="orderDraft.type === 'purchase'" :span="6"><el-form-item label="销售责任人"><el-link v-if="orderPageReadonly" type="primary" :underline="false" class="order-readonly-value link-value document-field-link" @click="openOwnerDetail(orderDraft.responsiblePerson)">{{ orderDraft.responsiblePerson || '—' }}</el-link><el-select v-else v-model="orderDraft.responsiblePerson" placeholder="请选择销售责任人"><el-option label="张晨" value="张晨" /><el-option label="李然" value="李然" /><el-option label="周敏" value="周敏" /><el-option label="王芳" value="王芳" /></el-select></el-form-item></el-col
                 ><el-col v-if="showProjectFollowup" :span="6"><el-form-item label="是否属于项目后返行单"><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.projectFollowup ? '是' : '否' }}</div><el-switch v-else v-model="orderDraft.projectFollowup" /></el-form-item></el-col
               ></el-row><div class="subsection-heading">组织信息</div><el-row :gutter="16" class="order-field-grid order-derived-field-grid"
                  ><el-col :span="6"><el-form-item label="合同签署主体"><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.entity }}</div><el-select v-else v-model="orderDraft.entity" :disabled="orderFieldLocked('entity')"><el-option label="四川科瑞供应链管理有限公司" value="四川科瑞供应链管理有限公司" /><el-option label="四川科瑞商贸有限公司" value="四川科瑞商贸有限公司" /></el-select></el-form-item></el-col
                 ><el-col :span="6"><el-form-item label="业务单元"><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.businessLine }}</div><el-select v-else v-model="orderDraft.businessLine" :disabled="orderFieldLocked('businessLine')"><el-option label="西南业务部" value="西南业务部" /><el-option label="商用事业部" value="商用事业部" /><el-option label="消费业务部" value="消费业务部" /></el-select></el-form-item></el-col
                 ><el-col :span="6"><el-form-item label="业务标签"><div v-if="orderPageReadonly" class="business-tag-list"><el-tag v-for="tag in orderDraft.businessTags" :key="tag" type="primary" size="small" effect="light">{{ tag }}</el-tag></div><el-select v-else v-model="orderDraft.businessTags" multiple tag-type="primary" class="business-tag-select"><el-option label="重点业务" value="重点业务" /><el-option label="渠道业务" value="渠道业务" /></el-select></el-form-item></el-col
                 ><el-col v-if="showHuaweiReporting" :span="6"><el-form-item label="华为报量"><div v-if="orderPageReadonly" class="order-readonly-value">{{ huaweiShopDisplay }}</div><el-select v-else v-model="orderDraft.hwShopConfigId" clearable placeholder="请选择店铺" @change="handleHuaweiShopChange"><el-option v-for="shop in huaweiShopOptions" :key="shop.id" :label="shop.shopName ? shop.shopName + '-' + shop.shopNo : shop.shopNo" :value="shop.id" /></el-select></el-form-item></el-col
                 ><el-col v-if="orderDraft.type === 'purchase'" :span="6"><el-form-item label="供应商订单号"><div class="supplier-order-code-summary"><span>{{ orderDraft.supplierOrderCodes[0] || '暂未录入' }}</span><small v-if="orderDraft.supplierOrderCodes.length > 1">共{{ orderDraft.supplierOrderCodes.length }}条</small><el-button link type="primary" @click="openSupplierOrderCodes">{{ canEditSupplierOrderCodes ? '修改' : '查看全部' }}</el-button></div></el-form-item></el-col
                 ><el-col v-if="orderDraft.type === 'purchase' && orderDraft.businessType === 'FA-以销定采'" :span="6"><el-form-item label="销售周期（天）"><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.salesDurationDays || '—' }} 天</div><el-input v-else :model-value="String(orderDraft.salesDurationDays || '')" inputmode="numeric" maxlength="4" placeholder="请输入整数" @input="setOrderDayValue('salesDurationDays', $event)"><template #suffix>天</template></el-input></el-form-item></el-col
               ></el-row><div class="subsection-heading">附件与说明</div><el-row :gutter="16" class="order-field-grid order-support-field-grid">
              <el-col :span="6"><el-form-item :label="orderDraft.type === 'purchase' ? '付款附件' : '附件'"><div class="order-attachment-field-content"><div v-if="orderAttachmentFiles.length" class="order-attachment-value-row"><el-button link type="primary" @click="orderAttachmentsExpanded = !orderAttachmentsExpanded">已上传{{ orderAttachmentFiles.length }}个 · {{ orderAttachmentsExpanded ? '收起' : '展开' }}</el-button></div><el-upload v-if="!orderPageReadonly" class="inline-attachment-upload" action="#" :auto-upload="false" :show-file-list="false" :limit="10" :file-list="orderAttachmentFiles" :on-change="handleOrderAttachmentChange"
                  ><div class="inline-upload-row"><span class="inline-upload-action"><Upload /><b>上传附件</b></span><span class="inline-upload-help">上限10个，最大100MB/个</span></div></el-upload><div v-if="orderAttachmentFiles.length && orderAttachmentsExpanded" class="supporting-file-list order-attachment-file-list"><div v-for="file in orderAttachmentFiles" :key="file.uid" class="supporting-file-row"><Document /><span :title="file.name">{{ file.name }}</span><small>{{ file.sizeLabel }}</small><el-button link type="primary" @click="ElMessage.info('演示附件，尚未接入真实文件预览')">预览</el-button><el-button v-if="orderPageReadonly" link @click="ElMessage.info('演示附件，暂无真实文件可下载')">下载</el-button><el-button v-else link type="danger" @click="removeOrderAttachmentFile(file)">删除</el-button></div></div><div v-else-if="!orderAttachmentFiles.length" class="supporting-file-empty">暂未上传附件</div></div></el-form-item></el-col>
              <el-col :span="18" class="order-support-note-col"><el-form-item label="备注"><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.remark || '—' }}</div><el-input v-else v-model="orderDraft.remark" type="textarea" :rows="3" maxlength="500" show-word-limit placeholder="请输入备注（选填）" /></el-form-item></el-col>
            </el-row></el-form>
          </article>
          <article id="order-delivery" class="section-card">
            <SectionTitle
              number="02"
              :title="
                orderDraft.type === 'purchase' ? '结算与到货' : '结算与履约'
              "
            /><el-form label-position="top" class="order-settlement-form"><div class="subsection-heading order-fulfillment-heading">{{ orderDraft.type === 'purchase' ? '到货信息' : '交付信息' }}</div
              ><el-row :gutter="16" class="order-field-grid order-fulfillment-grid"
                ><template v-if="orderDraft.type === 'sale'"
                  ><el-col :span="6"
                    ><el-form-item label="收货地址" required :error="orderValidationTriggered && !orderDraft.address ? '请选择收货地址' : ''"
                      ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.address || '—' }}</div><el-select v-else v-model="orderDraft.address" filterable placeholder="请选择客户收货地址" @change="handleOrderAddressChange"><el-option v-for="item in orderDraft.shippingAddressList" :key="orderAddressValue(item)" :label="`${item.provinceCityDistrict} / ${item.receiveAddress}（${item.contact}）`" :value="orderAddressValue(item)" /></el-select></el-form-item></el-col
                  ><el-col :span="6"
                    ><el-form-item label="联系人"
                      ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.contact }}</div><el-input v-else :model-value="orderDraft.contact" readonly class="order-derived-input" /></el-form-item></el-col
                  ><el-col :span="6"
                    ><el-form-item label="联系电话"
                      ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.phone }}</div><el-input v-else :model-value="orderDraft.phone" readonly class="order-derived-input" /></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="省市区"><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.province }}</div><el-input v-else :model-value="orderDraft.province" readonly class="order-derived-input" /></el-form-item></el-col
                  ><el-col :span="6"
                    ><el-form-item label="是否代交货"
                      ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.substitute ? '是' : '否' }}</div><el-switch v-else v-model="orderDraft.substitute" /></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="订单运费" required><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.freightMode || '—' }}</div><el-select v-else v-model="orderDraft.freightMode"><el-option label="运费包邮" value="运费包邮" /><el-option label="到付" value="到付" /></el-select></el-form-item></el-col
                  ></template
                ><template v-else
                  ><el-col :span="8"
                    ><el-form-item label="预计到货日期"
                      ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.arrivalDate || '—' }}</div><el-date-picker v-else
                        v-model="orderDraft.arrivalDate"
                        type="date"
                        value-format="YYYY-MM-DD" /></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="订单类型"
                      ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.orderType }}</div><el-select v-else v-model="orderDraft.orderType"><el-option label="普通采购订单" value="普通采购订单" /><el-option label="直发订单" value="直发订单" /></el-select></el-form-item></el-col
                  ><el-col :span="8"
                    ><el-form-item label="进项发票预计收回日期"
                      ><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.invoiceReturnDate || '—' }}</div><el-date-picker v-else v-model="orderDraft.invoiceReturnDate" type="date" value-format="YYYY-MM-DD" /></el-form-item></el-col></template></el-row
              ><div class="subsection-heading order-settlement-heading">{{ orderDraft.type === 'purchase' ? '付款与结算' : '收款与开票' }}</div><el-row :gutter="16" :class="['order-field-grid', 'order-settlement-grid', { 'sale-settlement-grid': orderDraft.type === 'sale' }]"
                ><template v-if="orderDraft.type === 'purchase'"
                  ><el-col :span="6"><el-form-item label="采购账期（天）" required><div v-if="orderPageReadonly" class="order-readonly-value emphasized-day-value">{{ orderDraft.billTime }} 天</div><el-input v-else-if="orderFieldLocked('billTime')" :model-value="String(orderDraft.billTime)" readonly class="order-derived-input"><template #suffix>天</template></el-input><el-input v-else :model-value="String(orderDraft.billTime)" inputmode="numeric" maxlength="4" placeholder="请输入整数" @input="setOrderDayValue('billTime', $event)"><template #suffix>天</template></el-input></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="发票类型" required><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.invoiceType === '专票' ? '增值税专用发票' : orderDraft.invoiceType === '普票' ? '增值税普通发票' : orderDraft.invoiceType || '—' }}</div><el-select v-else v-model="orderDraft.invoiceType" :disabled="orderFieldLocked('invoiceType')"><el-option label="增值税专用发票" value="专票" /><el-option label="增值税普通发票" value="普票" /></el-select></el-form-item></el-col
                  ><el-col v-if="showCapitalOccupied" :span="6"><el-form-item label="是否占用资金" required><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.capitalOccupied ? '是' : '否' }}</div><el-switch v-else v-model="orderDraft.capitalOccupied" /></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="合计金额"><div class="order-result-value">¥{{ orderTotalAmount.toLocaleString() }}</div></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="价保使用"
                      ><div v-if="orderPageReadonly" class="order-result-value">¥{{ Number(orderDraft.priceProtection || 0).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div><el-input-number v-else v-model="orderDraft.priceProtection" :min="0" :precision="2" :controls="false" class="order-money-input" /></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="折扣使用"><div v-if="orderPageReadonly" class="order-result-value">¥{{ Number(orderDraft.discount || 0).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div><el-input-number v-else v-model="orderDraft.discount" :min="0" :precision="2" :controls="false" class="order-money-input" /></el-form-item></el-col
                   ></template
                ><template v-else
                  ><el-col :span="6"><el-form-item label="销售账期（天）" required><div v-if="orderPageReadonly" class="order-readonly-value emphasized-day-value">{{ orderDraft.billTime }} 天</div><el-input v-else-if="orderFieldLocked('billTime')" :model-value="String(orderDraft.billTime)" readonly class="order-derived-input"><template #suffix>天</template></el-input><el-input v-else :model-value="String(orderDraft.billTime)" inputmode="numeric" maxlength="4" placeholder="请输入整数" @input="setOrderDayValue('billTime', $event)"><template #suffix>天</template></el-input></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="发票类型" required><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.invoiceType === '专票' ? '增值税专用发票' : orderDraft.invoiceType === '普票' ? '增值税普通发票' : orderDraft.invoiceType || '—' }}</div><el-select v-else v-model="orderDraft.invoiceType" :disabled="orderFieldLocked('invoiceType')"><el-option label="增值税专用发票" value="专票" /><el-option label="增值税普通发票" value="普票" /></el-select></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="订单金额"><div class="order-result-value">¥{{ orderTotalAmount.toLocaleString() }}</div></el-form-item></el-col
                  ><el-col v-if="showCapitalOccupied" :span="6"><el-form-item label="是否占用资金" required><div v-if="orderPageReadonly" class="order-readonly-value">{{ orderDraft.capitalOccupied ? '是' : '否' }}</div><el-switch v-else v-model="orderDraft.capitalOccupied" /></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="预收分配到此订单金额"><div v-if="orderPageReadonly" class="order-result-value">¥{{ Number(orderDraft.prepaymentAllocated || 0).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div><el-input-number v-else v-model="orderDraft.prepaymentAllocated" :min="0" :precision="2" :controls="false" class="order-money-input" /></el-form-item></el-col
                  ><el-col v-if="orderPageReadonly" :span="6"><el-form-item label="返利"><div v-if="orderPageReadonly" class="order-result-value">¥{{ Number(orderDraft.rebateAmount || 0).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div></el-form-item></el-col
                  ><el-col :span="6"><el-form-item label="价保使用"><div v-if="orderPageReadonly" class="order-result-value">¥{{ Number(orderDraft.priceProtection || 0).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div><el-input-number v-else v-model="orderDraft.priceProtection" :min="0" :precision="2" :controls="false" class="order-money-input" /></el-form-item></el-col
                   ><el-col v-if="orderPageReadonly" :span="6"><el-form-item label="折扣"><div v-if="orderPageReadonly" class="order-result-value">¥{{ Number(orderDraft.discount || 0).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div></el-form-item></el-col></template
              ></el-row>
              <el-form-item v-if="orderPageReadonly && orderDraft.type === 'sale' && activeOrderPage.data.dumpOrder && activeOrderPage.data.dumpIntoWarehouse" label="转储入库仓"><div class="order-readonly-value">{{ activeOrderPage.data.dumpIntoWarehouse }}</div></el-form-item>
              <el-form-item v-if="orderPageReadonly && orderDraft.type === 'purchase' && ['产品导向分销', 'FA-囤货分销'].includes(orderDraft.businessType)" label="订单备注"><div class="order-readonly-value">{{ activeOrderPage.data.freightRemark || '—' }}</div></el-form-item>
              <div id="order-auto-tasks" class="order-auto-task-subsection">
                <div class="subsection-heading order-auto-task-heading">后续任务</div>
                <div class="order-auto-task-list">
                  <div class="sale-order-auto-task">
                    <div class="order-auto-task-label">自动生成对账单</div>
                    <el-switch v-model="orderDraft.autoSettlement" :disabled="orderPageReadonly && !canEditOrderStatement" />
                  </div>
                  <div class="sale-order-auto-task">
                    <div class="order-auto-task-label">{{ orderDraft.type === 'purchase' ? '自动生成付款草稿' : '自动生成收款通知' }}</div>
                    <el-switch v-if="orderDraft.type === 'purchase'" v-model="orderDraft.autoPaymentDraft" :disabled="orderPageReadonly" />
                    <el-switch v-else v-model="orderDraft.autoReceiptNotice" :disabled="orderPageReadonly" />
                  </div>
                </div>
              </div>
            </el-form>
          </article>
          <article id="order-goods" class="section-card order-goods-section">
            <SectionTitle
              number="03"
              :title="orderDraft.type === 'purchase' ? '采购明细' : '销售明细'"
              ><el-button v-if="!orderPageReadonly && !orderUsesExistingContract" type="primary" :icon="Plus" @click="openProductDialog">添加商品</el-button
              ><el-button v-if="!orderPageReadonly && !orderUsesExistingContract" :icon="Upload">导入商品</el-button></SectionTitle
            ><GoodsDetailTabs ref="orderGoodsTabs" :main-label="orderDraft.type === 'purchase' ? '采购明细' : '销售明细'">
            <el-table :data="visibleOrderGoods" border>
              <el-table-column type="index" label="序号" width="55" fixed="left" />
              <el-table-column label="商品信息" min-width="420" fixed="left">
                <template #default="{ row }">
                  <div class="order-goods-product-stack">
                    <div :title="row.spuName"><small>SPU名称</small><el-tag v-if="isLowFlowGoods(row)" class="low-flow-product-tag" type="warning" size="small" effect="plain">低流速</el-tag><b>{{ row.spuName }}</b></div>
                    <div :title="row.skuName"><small>SKU名称</small><span>{{ row.skuName }}</span></div>
                    <div :title="row.skuCode"><small>SKU编码</small><span>{{ row.skuCode || '—' }}</span></div>
                  </div>
                </template>
              </el-table-column>
              <el-table-column :label="orderDraft.type === 'purchase' ? '采购数量' : '销售数量'" width="145" align="right">
                <template #default="{ row }"><div class="goods-quantity-action"><el-input-number v-if="!orderPageReadonly" v-model="row.purchaseQuantity" :min="1" controls-position="right" /><span v-else>{{ row.purchaseQuantity }}</span></div></template>
              </el-table-column>
              <template v-if="orderDraft.type === 'sale'">
                <el-table-column label="单台销售价" width="125" align="right"><template #default="{ row }"><el-input-number v-if="!orderPageReadonly && !orderUsesExistingContract" v-model="row.salePrice" :min="0" :precision="2" controls-position="right" /><span v-else>¥{{ Number(row.salePrice || 0).toLocaleString() }}</span></template></el-table-column>
                <el-table-column label="合计金额" width="135" align="right"><template #default="{ row }">¥{{ (row.purchaseQuantity * row.salePrice).toLocaleString() }}</template></el-table-column>
                <el-table-column label="当前仓可用库存" width="145" align="right"><template #default="{ row }"><el-link type="primary" @click="orderGoodsTabs?.openInventory(row)">{{ row.stock }}</el-link></template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('limitPrice')" label="销售限价" width="125" align="right"><template #default="{ row }">¥{{ Number(row.limitPrice || 0).toLocaleString() }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('discountPrice')" label="折扣单价" width="125" align="right"><template #default="{ row }">¥{{ Number(row.discountPrice ?? row.salePrice).toLocaleString() }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('deliveryMode')" label="交货单生成方式" width="145"><template #default>自动生成</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('partialOutbound')" label="允许部分出库" width="130"><template #default>不允许</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('inventorySource')" label="库存来源" width="110"><template #default>{{ orderDraft.businessType === '产品导向分销' || orderDraft.businessType === 'FA-囤货分销' ? '囤货' : '外采' }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('internalTrade')" label="内部交易配置" width="130"><template #default>无</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('occupiedStock')" label="当前占用库存" width="125" align="right"><template #default>0</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('deliveryQuantity')" label="已生成交货单数量" width="155" align="right"><template #default>0</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('outboundQuantity')" label="已出库数量" width="120" align="right"><template #default>0</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('outboundWarehouse')" label="出库仓库" width="135"><template #default>成都中心仓</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('prc')" label="PRC" width="100"><template #default>—</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('remark')" label="备注" min-width="160"><template #default="{ row }">{{ row.remark || '—' }}</template></el-table-column>
              </template>
              <template v-else>
                <el-table-column label="库存数量" width="105" align="right"><template #default="{ row }"><el-link type="primary" @click="orderGoodsTabs?.openInventory(row)">{{ row.stock }}</el-link></template></el-table-column>
                <el-table-column prop="goodsStatus" label="商品状态" width="110"><template #default="{ row }"><span>{{ row.goodsStatus }}</span></template></el-table-column>
                <el-table-column label="采购单价" width="125" align="right"><template #default="{ row }"><el-input-number v-if="!orderPageReadonly" v-model="row.purchaseAmount" :min="0" :precision="2" controls-position="right" /><span v-else>¥{{ Number(row.purchaseAmount || 0).toLocaleString() }}</span></template></el-table-column>
                <el-table-column label="合计金额" width="135" align="right"><template #default="{ row }">¥{{ (row.purchaseQuantity * row.purchaseAmount).toLocaleString() }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('firstInboundDate')" label="首批入库时间" width="135"><template #default="{ row }">{{ row.firstInboundDate || '—' }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('turnoverMonths')" label="预计周转/月" width="125" align="right"><template #default="{ row }">{{ row.turnoverMonths ?? '—' }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('inboundQuantity')" label="已入库数量" width="120" align="right"><template #default="{ row }">{{ orderPageReadonly ? (row.inboundQuantity ?? 0) : '提交后生成' }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('lastPurchasePrice')" label="上次采购单价" width="135" align="right"><template #default="{ row }">¥{{ Number(row.lastPurchasePrice || 0).toLocaleString() }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('warehouseName')" label="入库仓库" width="165"><template #default="{ row }"><span v-if="orderPageReadonly">{{ row.warehouseName || '—' }}</span><el-select v-else v-model="row.warehouseName" size="small" placeholder="请选择入库仓库"><el-option label="成都中心仓" value="成都中心仓" /><el-option label="华东中转仓" value="华东中转仓" /><el-option label="深圳直发仓" value="深圳直发仓" /></el-select></template></el-table-column>
                <el-table-column v-if="hasHuaweiShop && showOrderGoodsColumn('huaweiCode')" label="华为商品编码" width="145"><template #default="{ row }">{{ row.huaweiCode || '—' }}</template></el-table-column>
                <el-table-column v-if="hasHuaweiShop && showOrderGoodsColumn('huaweiEnabled')" label="启用华为报量" width="135"><template #default="{ row }">{{ row.huaweiEnabled ? '是' : '否' }}</template></el-table-column>
                <el-table-column v-if="showOrderGoodsColumn('remark')" label="备注" min-width="160"><template #default="{ row }">{{ row.remark || '—' }}</template></el-table-column>
              </template>
            </el-table>
            <div v-if="orderPageReadonly && activeOrderGoods.length > orderGoodsDefaultVisibleCount" class="order-goods-display-toggle">
              <el-button link type="primary" @click="orderGoodsExpanded = !orderGoodsExpanded">
                {{ orderGoodsExpanded ? '收起商品明细' : `展开全部（共${activeOrderGoods.length}项，另有${activeOrderGoods.length - orderGoodsDefaultVisibleCount}项）` }}
              </el-button>
              <span v-if="!orderGoodsExpanded">当前展示前 {{ orderGoodsDefaultVisibleCount }} 项</span>
            </div>
            <div class="goods-table-summary">
              <span>SKU种类：{{ activeOrderGoods.length }}</span
              ><span>合计数量：{{ orderTotalQuantity }}</span
              ><span>合计金额：¥{{ orderTotalAmount.toLocaleString() }}</span
              >
            </div>
            </GoodsDetailTabs>
          </article>
          <article v-if="showGeneratedSaleContract" id="order-contract-info" class="section-card">
            <SectionTitle number="04" title="销售合同信息" />
            <el-form label-position="top" class="order-contract-form" :disabled="orderPageReadonly">
              <el-form-item label="合同情况" required class="contract-mode-form-item"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ contractModeLabel(orderDraft.contractSituation) }}</div><el-radio-group v-else v-model="orderDraft.contractSituation" class="contract-mode-cards"><el-radio label="generated"><strong>系统生成合同</strong><span>填写合同条款后，由系统生成合同文件</span></el-radio><el-radio label="upload"><strong>上传合同</strong><span>填写合同编号并上传已有合同文件</span></el-radio><el-radio label="framework"><strong>适用框架协议</strong><span>选择框架协议，仅上传订单证明文件</span></el-radio></el-radio-group></el-form-item>
              <div v-if="orderDraft.contractSituation === 'framework'" class="contract-field-group-title">合同文件</div>
              <el-row v-if="orderDraft.contractSituation === 'framework'" :gutter="16">
                <el-col :span="8"><el-form-item label="框架协议编号"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.frameworkCode || '—' }}</div><el-select v-else v-model="orderDraft.frameworkCode"><el-option label="KJXY-2026-0086" value="KJXY-2026-0086" /><el-option label="KJXY-2026-0092" value="KJXY-2026-0092" /></el-select></el-form-item></el-col>
                <el-col :span="8"><el-form-item label="框架协议附件"><el-link type="primary">框架协议正文-KJXY-2026-0086.pdf</el-link></el-form-item></el-col>
                <el-col :span="8"><el-form-item label="订单证明文件"><div v-if="orderPageReadonly"><el-link type="primary">订单证明文件-销售订单.pdf</el-link></div><el-upload v-else action="#" :auto-upload="false" :show-file-list="false" :limit="10" :on-change="handleOrderProofUpload"><el-button class="compact-upload-trigger" type="primary" link :icon="Upload">上传订单证明文件</el-button></el-upload></el-form-item></el-col>
              </el-row>
              <div v-if="orderDraft.contractSituation !== 'framework'" class="contract-field-group-title">金额与结算</div>
              <el-row v-if="orderDraft.contractSituation !== 'framework'" :gutter="16">
                <el-col v-if="orderDraft.contractSituation !== 'framework'" :span="8"><el-form-item label="合同税率情况"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.contractTaxRate }}</div><el-select v-else v-model="orderDraft.contractTaxRate"><el-option label="13%" value="13%" /><el-option label="6%" value="6%" /></el-select></el-form-item></el-col>
                <el-col v-if="orderDraft.contractSituation !== 'framework'" :span="8"><el-form-item label="付款方式"><div class="order-result-value">{{ orderDraft.paymentMethod || '—' }}</div></el-form-item></el-col>
                <template v-if="orderDraft.contractSituation !== 'framework'">
                  <el-col :span="8"><el-form-item label="合同总金额（含税）"><div class="order-result-value">¥{{ orderTotalAmount.toLocaleString() }}</div></el-form-item></el-col>
                  <el-col :span="8"><el-form-item label="合同总金额（不含税）"><div class="order-result-value">¥{{ (orderTotalAmount / 1.13).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div></el-form-item></el-col>
                  <el-col :span="8"><el-form-item label="合同税额"><div class="order-result-value">¥{{ (orderTotalAmount - orderTotalAmount / 1.13).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div></el-form-item></el-col>
                </template>
               </el-row>
              <SaleContractInfoFields v-if="orderDraft.contractSituation === 'generated'" :model="orderDraft" source="order" section="settlement" :amount="`¥${orderTotalAmount.toLocaleString()}`" :readonly="orderPageReadonly" />
              <div v-if="orderDraft.contractSituation === 'generated'" class="contract-field-group-title">交付与履约</div>
              <SaleContractInfoFields v-if="orderDraft.contractSituation === 'generated'" :model="orderDraft" source="order" section="delivery" :amount="`¥${orderTotalAmount.toLocaleString()}`" :readonly="orderPageReadonly" @add-address="addContractShippingAddress('order')" @remove-address="removeContractShippingAddress('order', $event)" />
              <div v-if="orderDraft.contractSituation !== 'framework'" class="contract-field-group-title">用印信息</div>
              <el-row v-if="orderDraft.contractSituation !== 'framework'" :gutter="16">
                <el-col :span="8"><el-form-item label="用印方式"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.printingMethod }}</div><el-select v-else v-model="orderDraft.printingMethod"><el-option label="电子用印" value="电子用印" /><el-option label="线下用印" value="线下用印" /></el-select></el-form-item></el-col>
                <el-col :span="8"><el-form-item label="用印情况"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.printingSituation }}</div><el-select v-else v-model="orderDraft.printingSituation"><el-option label="双方用印" value="双方用印" /><el-option label="我方用印" value="我方用印" /><el-option label="对方用印" value="对方用印" /></el-select></el-form-item></el-col>
                <el-col :span="8"><el-form-item label="印章需求"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.sealRequirements || '—' }}</div><el-select v-else v-model="orderDraft.sealRequirements"><el-option label="合同专用章" value="合同专用章" /><el-option label="公章" value="公章" /><el-option label="其他" value="其他" /></el-select></el-form-item></el-col>
                <el-col v-if="orderDraft.sealRequirements === '其他'" :span="8"><el-form-item label="其他用印说明"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.otherSealRemark || '—' }}</div><el-input v-else v-model="orderDraft.otherSealRemark" /></el-form-item></el-col>
                <el-col :span="8"><el-form-item label="审批后自动用印"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.autoSeal ? '是' : '否' }}</div><el-switch v-else v-model="orderDraft.autoSeal" /></el-form-item></el-col>
                <el-col :span="8"><el-form-item label="是否需要邮寄"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.needMail ? '是' : '否' }}</div><el-switch v-else v-model="orderDraft.needMail" /></el-form-item></el-col>
                <el-col :span="8"><el-form-item label="收件人信息"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.receiveInfo || '—' }}</div><el-input v-else v-model="orderDraft.receiveInfo" :disabled="!orderDraft.needMail" /></el-form-item></el-col>
              </el-row>
              <div class="contract-field-group-title">附件与说明</div>
              <el-form-item label="备注"><div v-if="orderPageReadonly" class="contract-readonly-value">{{ orderDraft.contractRemark || '—' }}</div><el-input v-else v-model="orderDraft.contractRemark" type="textarea" :rows="2" /></el-form-item>
            </el-form>
          </article>
          <article v-if="showSavedOrderContract" id="order-saved-contract-info" class="section-card">
            <SectionTitle :number="savedOrderContractNumber" title="订单合同信息" />
            <el-form label-position="top"><el-row :gutter="16" class="order-field-grid order-saved-contract-fields">
              <el-col v-for="field in savedOrderContractFields" :key="field.label" :span="6">
                <el-form-item :label="field.label">
                  <div class="order-readonly-value">{{ field.value }}<el-button v-if="field.copy && field.value !== '—'" link type="primary" @click="copySavedOrderContractValue(field.value)">复制</el-button></div>
                </el-form-item>
              </el-col>
            </el-row></el-form>
          </article>
          <article
            v-if="orderPageReadonly"
            id="order-followup-documents"
            class="section-card order-followup-documents"
          >
            <SectionTitle :number="orderFollowupNumber" title="后续业务单据" />
            <p class="order-followup-summary">{{ orderDraft.type === 'purchase' ? '付款、结算、收票与退货' : '收款、结算、开票与退货' }}</p>
            <el-tabs v-model="purchaseRelatedTab" class="purchase-related-tabs">
              <template v-if="orderDraft.type === 'purchase'">
              <el-tab-pane name="payment"><template #label><span class="purchase-progress-tab"><b>付款详情（2）</b><small v-if="activeOrderPage.orderPageMode === 'detail'">已付 ¥100,000 / ¥299,000</small></span></template><el-table :data="purchasePaymentDetails" border size="small"><el-table-column v-for="column in orderFollowupColumns('purchase', 'payment')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
              <el-tab-pane name="settlement"><template #label><span class="purchase-progress-tab"><b>结算详情（1）</b><small v-if="activeOrderPage.orderPageMode === 'detail'">已结算 ¥299,000 / ¥299,000</small></span></template><el-table :data="purchaseSettlementDetails" border size="small"><el-table-column v-for="column in orderFollowupColumns('purchase', 'settlement')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
              <el-tab-pane name="invoice"><template #label><span class="purchase-progress-tab"><b>收票详情（1）</b><small v-if="activeOrderPage.orderPageMode === 'detail'">已收票 ¥120,000 / ¥299,000</small></span></template><el-table :data="purchaseInvoiceDetails" border size="small"><el-table-column v-for="column in orderFollowupColumns('purchase', 'invoice')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
              <el-tab-pane name="return"><template #label><span class="purchase-progress-tab"><b>退货详情（0）</b><small v-if="activeOrderPage.orderPageMode === 'detail'">暂无退货</small></span></template><el-table :data="[]" border size="small" empty-text="暂无退货记录"><el-table-column v-for="column in orderFollowupColumns('purchase', 'return')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
              </template>
              <template v-else>
                <el-tab-pane name="receipt"><template #label><span class="purchase-progress-tab"><b>收款详情（2）</b><small>已收 ¥106,800 / ¥{{ orderTotalAmount.toLocaleString() }}</small></span></template><el-table :data="saleReceiptDetails" border size="small"><el-table-column v-for="column in orderFollowupColumns('sale', 'receipt')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
                <el-tab-pane name="settlement"><template #label><span class="purchase-progress-tab"><b>结算详情（1）</b><small>已结算 ¥178,000 / ¥{{ orderTotalAmount.toLocaleString() }}</small></span></template><el-table :data="saleSettlementDetails" border size="small"><el-table-column v-for="column in orderFollowupColumns('sale', 'settlement')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
                <el-tab-pane name="invoice"><template #label><span class="purchase-progress-tab"><b>开票详情（1）</b><small>已开票 ¥120,000 / ¥{{ orderTotalAmount.toLocaleString() }}</small></span></template><el-table :data="saleInvoiceDetails" border size="small"><el-table-column v-for="column in orderFollowupColumns('sale', 'invoice')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
                <el-tab-pane name="return"><template #label><span class="purchase-progress-tab"><b>退货详情（0）</b><small>暂无退货</small></span></template><el-table :data="[]" border size="small" empty-text="暂无退货记录"><el-table-column v-for="column in orderFollowupColumns('sale', 'return')" :key="column.prop" :prop="column.prop" :label="column.label" :min-width="column.width" :align="column.money ? 'right' : 'left'"><template #default="{ row }"><el-link v-if="column.prop === 'code'" type="primary" @click="ElMessage.info('演示单据，尚未接入真实单据详情')">{{ row[column.prop] || '—' }}</el-link><span v-else>{{ row[column.prop] ?? '—' }}</span></template></el-table-column></el-table></el-tab-pane>
              </template>
            </el-tabs>
          </article>
          <article
            v-if="orderPageReadonly && orderDraft.type === 'sale'"
            id="order-customer-credit"
            class="section-card customer-credit-section"
          >
            <SectionTitle :number="String(Number(orderFollowupNumber) + 1).padStart(2, '0')" title="客户资信信息" />
            <CustomerCreditPanel
              :snapshot="activeOrderPage.orderPageMode === 'audit'"
              @inspect="(label) => ElMessage.info(`查看${label}明细`)"
            />
          </article>
        </div>
          <div
            v-if="!orderPageReadonly"
            class="bottom-actions"
          >
            <el-button @click="requestClose(activeTab)">取消</el-button
            ><el-button @click="saveOrderDraft">保存草稿</el-button
            ><el-button type="primary" @click="submitOrder"
              >提交审批</el-button
            >
          </div>
          <div v-if="orderDetailEditing && activeOrderPage.orderPageMode === 'detail'" class="bottom-actions">
            <el-button @click="cancelOrderDetailModification">取消</el-button>
            <el-button type="primary" @click="saveOrderDetailModification">保存修改</el-button>
          </div>
          <footer
            v-if="activeOrderPage.orderPageMode === 'audit'"
            :class="['approval-operation-dock', 'compact', { 'is-return-mode': approvalDecision === 'return' }]"
          >
            <div class="approval-compact-fields">
              <span class="approval-compact-label">审批操作</span>
              <el-radio-group v-model="approvalDecision">
                <el-radio value="approve">通过</el-radio>
                <el-radio value="reject">驳回</el-radio>
                <el-radio value="return">退回</el-radio>
              </el-radio-group>
              <el-input
                v-if="approvalDecision !== 'return'"
                v-model="approvalOperationRemark"
                type="textarea"
                :autosize="{ minRows: 1, maxRows: 3 }"
                maxlength="500"
                show-word-limit
                :placeholder="
                  approvalDecision === 'reject'
                    ? '请输入驳回原因（必填）'
                    : approvalDecision === 'return'
                      ? '请输入退回原因（必填）'
                    : '填写审批意见（选填）'
                "
              />
              <el-button
                v-if="approvalDecision !== 'return'"
                type="primary"
                :loading="approvalSubmitting"
                :disabled="approvalSubmitting"
                @click="submitApprovalOperation"
                >提交</el-button
              >
            </div>
            <div v-if="approvalDecision === 'return'" class="approval-return-panel">
              <div class="approval-return-heading">
                <strong><i>*</i>退回节点</strong>
                <span>被勾选人处理后，将按原流程继续审批</span>
              </div>
              <el-table
                :data="approvalReturnNodeRows"
                border
                size="small"
                max-height="160"
              >
                <el-table-column width="48" align="center">
                  <template #default="{ row }">
                    <el-checkbox v-model="row.selected" />
                  </template>
                </el-table-column>
                <el-table-column prop="order" label="序号" width="64" />
                <el-table-column prop="name" label="节点名称" min-width="260" />
                <el-table-column prop="approver" label="审批人/提交人" min-width="180" />
                <el-table-column prop="opinion" label="审批意见" min-width="220" />
              </el-table>
              <div class="approval-return-reason">
                <label><i>*</i>退回原因</label>
                <el-input
                  v-model="approvalOperationRemark"
                  type="textarea"
                  :rows="1"
                  maxlength="500"
                  show-word-limit
                  placeholder="请输入退回原因"
                />
              </div>
              <div class="approval-return-actions">
                <el-button @click="cancelApprovalReturn">取消</el-button>
                <el-button type="primary" :loading="approvalSubmitting" :disabled="approvalSubmitting" @click="submitApprovalOperation">提交</el-button>
              </div>
            </div>
          </footer>
        </div>
        <aside :class="['contract-side-directory', 'order-side-directory', { collapsed: orderWorkbenchCollapsed }]">
          <button class="workbench-boundary-toggle" :title="orderWorkbenchCollapsed ? '展开右侧工作台' : '收起右侧工作台'" @click="orderWorkbenchCollapsed = !orderWorkbenchCollapsed">
            <span>{{ orderWorkbenchCollapsed ? '‹' : '›' }}</span><em v-if="orderWorkbenchCollapsed">{{ orderDraft.type === 'sale' ? 3 : 2 }}</em>
          </button>
          <div class="contract-side-scroll">
          <section v-if="!orderPageReadonly" v-show="!orderWorkbenchCollapsed" class="order-overview-card">
            <div><b>{{ activeOrderPage.orderPageMode === 'create' ? '关键指标' : '订单概览' }}</b><small>实时计算</small></div>
            <template v-if="activeOrderPage.orderPageMode === 'create'">
              <p><span>{{ orderDraft.type === 'purchase' ? '合计金额' : '订单金额' }}</span><strong>¥{{ orderTotalAmount.toLocaleString() }}</strong></p>
              <p><span>{{ orderDraft.type === 'purchase' ? '采购账期' : '销售账期' }}</span><strong>{{ orderDraft.billTime }}天</strong></p>
            </template>
            <template v-else>
              <p><span>{{ orderDraft.type === 'purchase' ? '合计金额' : '订单金额' }}</span><strong>¥{{ orderTotalAmount.toLocaleString() }}</strong></p>
              <p><span>{{ orderDraft.type === 'purchase' ? '采购账期' : '销售账期' }}</span><strong>{{ orderDraft.billTime }}天</strong></p>
            </template>
          </section>
          <section v-show="!orderWorkbenchCollapsed" class="flow-navigation-card">
            <div class="flow-control-toggle"><List /><span>模块导航</span></div>
            <button
              v-for="item in orderModules"
              :key="item.id"
              :class="[
                'flow-control-item',
                { active: item.id === currentOrderModule },
              ]"
              @click="jumpToOrderModule(item.id)"
            >
              <span>{{ item.order }}</span
              ><b>{{ item.label }}</b>
            </button>
          </section>
          <div v-show="!orderWorkbenchCollapsed" class="flow-status-reminders contract-status-reminders">
            <div><b>风险与提醒</b><span>{{ orderDraft.type === 'purchase' ? '2项风险' : '3项风险' }}</span></div>
            <template v-if="orderDraft.type === 'purchase'"><button class="risk-item risk-critical" @click="openSupplierDetail(orderDraft.partyName, 'supplier')"><span>供应商状态</span><strong class="risk-status-tag">黑名单</strong></button><button class="risk-item risk-critical" @click="orderPageReadonly ? jumpToOrderModule('order-followup-documents') : ElMessage.info('查看供应商已付款超期未入库明细')"><span>已付款超期未入库金额</span><strong class="risk-value">¥120,000.00</strong></button></template
            ><template v-else><button class="risk-item risk-critical" @click="orderPageReadonly ? jumpToOrderModule('order-customer-credit') : ElMessage.info('查看客户超期应收明细')"><span>客户存在超期应收</span><strong class="risk-value">¥249,836.00</strong></button><button class="risk-item risk-critical" @click="orderPageReadonly ? jumpToOrderModule('order-customer-credit') : ElMessage.info('查看客户额度占用明细')"><span>当前可用额度为负</span><strong class="risk-value">超额 ¥524,692.00</strong></button><button class="risk-item risk-critical" @click="orderPageReadonly ? jumpToOrderModule('order-customer-credit') : ElMessage.info('查看客户超期明细')"><span>当前最长超期</span><strong class="risk-value">34 天</strong></button></template>
          </div></div>
        </aside>
      </section></Teleport
    >
    <el-dialog v-model="supplierOrderCodesVisible" :title="canEditSupplierOrderCodes ? '修改供应商订单号' : '查看供应商订单号'" width="620px" append-to-body>
      <p class="supplier-order-code-tip">每行一条，可录入任意格式内容；默认页面只展示第一条。</p>
      <el-input v-model="supplierOrderCodesDraft" type="textarea" :rows="9" :readonly="!canEditSupplierOrderCodes" placeholder="请输入供应商订单号，每行一条" />
      <template #footer><el-upload v-if="canEditSupplierOrderCodes" action="#" :auto-upload="false" :show-file-list="false" accept=".txt,.csv" :on-change="handleSupplierOrderCodeImport"><el-button>批量导入</el-button></el-upload><el-button @click="supplierOrderCodesVisible = false">{{ canEditSupplierOrderCodes ? '取消' : '关闭' }}</el-button><el-button v-if="canEditSupplierOrderCodes" type="primary" @click="saveSupplierOrderCodes">保存</el-button></template>
    </el-dialog>
    <el-drawer v-model="contractSupplierVisible" title="供应商详情" size="460px" append-to-body>
      <p class="contract-supplier-placeholder">字段复用现供应商详情字段</p>
    </el-drawer>
    <PartyDetailDrawer v-model="partyDrawerVisible" :name="partyDrawerName" :kind="partyDrawerKind" />
  </div>
</template>

<script setup>
import GoodsDetailTabs from "../components/GoodsDetailTabs.vue";
import PartyDetailDrawer from "../components/PartyDetailDrawer.vue";
import CustomerCreditPanel from "../components/CustomerCreditPanel.vue";
import SaleContractInfoFields from "../components/SaleContractInfoFields.vue";
import PurchaseContractInfoFields from "../components/PurchaseContractInfoFields.vue";
import {
  computed,
  defineComponent,
  h,
  reactive,
  ref,
  nextTick,
  onMounted,
  watch,
} from "vue";
import { ElMessage, ElMessageBox } from "element-plus";
import {
  List,
  Checked,
  Plus,
  Search,
  Setting,
  Close,
  Printer,
  DocumentChecked,
  CircleCheckFilled,
  WarningFilled,
  Upload,
  Document,
  InfoFilled,
  QuestionFilled,
  Refresh,
  Clock,
  Filter,
  ArrowDown,
  Link,
} from "@element-plus/icons-vue";

const SectionTitle = defineComponent({
  props: ["number", "title"],
  setup(props, { slots }) {
    return () =>
      h("div", { class: "section-heading" }, [
        h("span", { class: "section-number" }, props.number),
        h("h2", props.title),
        h("div", { class: "section-extra" }, slots.default?.()),
      ]);
  },
});
const RelatedTable = defineComponent({
  props: ["type"],
  setup(props) {
    const saleColumns = [
      ["index", "序号", 70],
      ["code", "销售订单编号", 180],
      ["salesman", "业务员", 110],
      ["created", "制单时间", 160],
      ["approvedAt", "审核完成时间", 160],
      ["sku", "商品SKU", 220],
      ["amount", "订单金额", 130, "right"],
    ];
    const purchaseColumns = [
      ["index", "序号", 70],
      ["code", "单据编号", 180],
      ["salesman", "业务员", 110],
      ["entity", "合同签署主体", 220],
      ["created", "制单时间", 160],
      ["status", "订单状态", 110],
      ["sku", "商品SKU", 220],
      ["amount", "订单金额", 130, "right"],
    ];
    const contractColumns = [
      ["code", "合同编号", 180],
      ["owner", "责任人", 110],
      ["created", "制单时间", 160],
      ["amount", "合同金额", 130, "right"],
      ["status", "合同状态", 110],
    ];
    const saleRows = [
      {
        code: "XSDD-202608-286", sku: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", approvedAt: "2026-08-21 10:20", status: "已完成", contractSituation: "已签合同",
        budgetCode: "YSGL-202608-02660", customer: "成都星海科技有限公司",
        commerceName: "成都星海科技有限公司", businessType: "产品导向分销",
        businessUnit: "西南业务部", salesman: "张晨", billTime: 30,
        contractCode: "XSHT-202608-018", department: "销售部", created: "2026-08-20 14:30",
        invoiceType: "专用发票", amount: "¥268,000.00", outboundAmount: "¥268,000.00",
        invoiceAmount: "¥268,000.00", paidAmount: "¥268,000.00", creator: "李然", remark: "—",
      },
      {
        code: "XSDD-202608-281", sku: "ThinkBook 16+ Ultra 5 / 32G / 1TB", approvedAt: "—", status: "审批中", contractSituation: "待签合同",
        budgetCode: "YSGL-202608-02660", customer: "成都星海科技有限公司",
        commerceName: "成都星海科技有限公司", businessType: "产品导向分销",
        businessUnit: "西南业务部", salesman: "张晨", billTime: 30,
        contractCode: "—", department: "销售部", created: "2026-08-19 10:15",
        invoiceType: "专用发票", amount: "¥60,000.00", outboundAmount: "¥0.00",
        invoiceAmount: "¥0.00", paidAmount: "¥0.00", creator: "李然", remark: "分批交付",
      },
    ];
    const purchaseRows = [{
      code: "CGDD-202608-103", sku: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", contractSituation: "已签合同", directDelivery: "否",
      status: "待入库", budgetCode: "YSGL-202608-02660", businessType: "产品导向分销",
      businessUnit: "西南业务部", entity: "四川科瑞供应链管理有限公司",
      supplier: "四川智联商贸有限公司", commerceName: "四川智联商贸有限公司",
      salesman: "张晨", purchaseOwner: "张晨", saleOwner: "张晨", billTime: 30,
      contractCode: "CGHT-202608-00192", department: "采购部", created: "2026-08-20 14:30",
      invoiceType: "专用发票", amount: "¥268,000.00", priceProtection: "¥0.00",
      discount: "¥0.00", returnAmount: "¥0.00", inboundAmount: "¥0.00",
      invoiceAmount: "¥0.00", paidAmount: "¥0.00", payStatus: "未付款", creator: "李然", remark: "—",
    }];
    const contractRows = [{
      code: "XSHT-202608-018", owner: "李然", created: "2026-08-20 14:30",
      amount: "¥268,000.00", status: "已生效",
    }];
    return () =>
      h(resolveComponent("el-table"), {
        data: props.type === "销售订单" ? saleRows : props.type === "采购订单" ? purchaseRows : contractRows,
        border: true,
      }, () => (props.type === "销售订单" ? saleColumns : props.type === "采购订单" ? purchaseColumns : contractColumns)
        .map(([prop, label, width, align]) => {
          const columnProps = { prop, label, minWidth: width, align, showOverflowTooltip: true };
          if (prop === "index") return h(resolveComponent("el-table-column"), { ...columnProps, type: "index" });
          if (prop === "code" && (props.type === "销售订单" || props.type === "采购订单")) {
            return h(resolveComponent("el-table-column"), columnProps, {
              default: ({ row }) => h(resolveComponent("el-link"), {
                type: "primary",
                underline: false,
                onClick: () => openOrderDetail(row, props.type === "销售订单" ? "sale" : "purchase"),
              }, () => row.code),
            });
          }
          if (prop === "budgetCode") {
            return h(resolveComponent("el-table-column"), columnProps, {
              default: ({ row }) => row.budgetCode && row.budgetCode !== "-"
                ? h(resolveComponent("el-link"), {
                    type: "primary",
                    underline: false,
                    onClick: () => openBudgetByCode(row.budgetCode),
                  }, () => row.budgetCode)
                : h("span", "—"),
            });
          }
          if (prop === "customer" || prop === "supplier") {
            return h(resolveComponent("el-table-column"), columnProps, {
              default: ({ row }) => h(resolveComponent("el-link"), {
                type: "primary",
                underline: false,
                onClick: () => openSupplierDetail(row[prop], prop === "supplier" ? "supplier" : "customer"),
              }, () => row[prop] || "—"),
            });
          }
          if (["salesman", "purchaseOwner", "saleOwner", "owner"].includes(prop)) {
            return h(resolveComponent("el-table-column"), columnProps, {
              default: ({ row }) => h(resolveComponent("el-link"), {
                type: "primary",
                underline: false,
                onClick: () => openOwnerDetail(row[prop]),
              }, () => row[prop] || "—"),
            });
          }
          return h(resolveComponent("el-table-column"), columnProps);
        }));
  },
});
import { resolveComponent } from "vue";

const { prototypeVariant = "default" } = defineProps({
  prototypeVariant: { type: String, default: "default" },
});

const budgetGoodsTabs = ref(null);
const contractDetailGoodsTabs = ref(null);
const contractCreateGoodsTabs = ref(null);
const orderGoodsTabs = ref(null);
const contractDetailBudgetPanels = ref([]);
const contractSourceOrderPanels = ref([]);
const contractCreateBudgetPanels = ref([]);
const orderDetailBudgetPanels = ref([]);

const budgets = ref([
  {
    code: "YSGL-202608-02660",
    owner: "张晨",
    customer: "成都星海科技有限公司",
    supplier: "成都星海科技有限公司",
    projectFollowup: false,
    validDays: 60,
    businessUnit: "西南业务部",
    businessTags: ["重点业务"],
    type: "产品导向分销",
    revenue: "¥328,000.00",
    margin: "18.42%",
    status: "审批中",
    version: 1,
    modifyRecord: "查看修改记录",
    created: "2026-08-21 09:42",
    entity: "四川科瑞供应链管理有限公司",
  },
  {
    code: "YSGL-202608-02658",
    supplement: "【演示说明】本预算按分批采购、分阶段销售执行。低流速商品销售计划及价格依据见附件，采购前请核对供应商最新报价。",
    owner: "周敏",
    customer: "重庆恒信贸易有限公司",
    supplier: "四川智联商贸有限公司",
    projectFollowup: false,
    validDays: 60,
    businessUnit: "西南业务部",
    businessTags: ["重点业务"],
    type: "FA囤货",
    revenue: "¥516,800.00",
    margin: "21.30%",
    status: "审批完成",
    version: 2,
    modifyRecord: "查看修改记录",
    created: "2026-08-18 09:42",
    entity: "四川科瑞供应链管理有限公司",
  },
  {
    code: "YSGL-202608-02651",
    owner: "李然",
    customer: "成都启明科技有限公司",
    supplier: "成都云帆数码有限公司",
    projectFollowup: false,
    validDays: 60,
    businessUnit: "西南业务部",
    businessTags: ["重点业务"],
    type: "产品导向分销",
    revenue: "¥186,000.00",
    margin: "16.85%",
    status: "草稿",
    version: 0,
    created: "2026-08-17 11:20",
    entity: "四川科瑞供应链管理有限公司",
  },
]);
const orderKeyword = ref(""),
  saleOrderStatus = ref("全部"),
  purchaseOrderStatus = ref("全部");
const saleOrderRows = ref([
  {
    code: "XSDD-202608-02816",
    isFrameworkAgreement: 0, isContractApproved: 1, isConfidential: 0,
    contractAddress: "演示合同评审链接-XSHT-202608-00020", contractName: "销售合同示例",
    signTime: "2026-08-20", contractRemark: "演示保存的合同备注",
    status: "审批中",
    contractSituation: "有单项合同",
    budgetCode: "YSGL-202608-02660",
    customer: "成都星海科技有限公司",
    businessType: "产品导向分销",
    businessUnit: "西南业务部",
    salesman: "张晨",
    creationMethod: "合同和订单一起审核",
    billTime: 30,
    contractCode: "XSHT-202608-00020",
    department: "销售部",
    entity: "四川科瑞供应链管理有限公司",
    created: "2026-08-24 10:30",
    invoiceType: "专票",
    amount: "¥356,000.00",
    outboundAmount: "¥0.00",
    invoiceAmount: "¥0.00",
    paidAmount: "¥0.00",
    documentSource: "线下",
    creator: "张晨",
    prepaymentAllocated: "¥106,800.00",
    rebateAmount: "¥4,900.00",
    discountAmount: "¥0.00",
    freightRemark: "运费包邮",
    substituteDelivery: "否",
    contact: "张三",
    phone: "18425652358",
    address: "四川省成都市高新区天府大道",
    autoSettlement: "是",
    autoPaymentNotice: "是",
    priceProtection: "¥0.00",
    tags: ["重点业务"],
    remark: "按销售订单约定执行",
    attachment: "—",
  },
  {
    code: "XSDD-202608-02792",
    isFrameworkAgreement: 1, frameworkAgreementCode: "KJXY-2026-0086",
    status: "待发货",
    contractSituation: "适用框架协议",
    budgetCode: "YSGL-202608-02658",
    customer: "重庆恒信贸易有限公司",
    businessType: "产品导向分销",
    businessUnit: "西南业务部",
    salesman: "周敏",
    billTime: 45,
    contractCode: "KJXY-2026-0086",
    department: "渠道部",
    created: "2026-08-22 15:16",
    invoiceType: "专票",
    amount: "¥516,800.00",
    outboundAmount: "¥186,000.00",
    invoiceAmount: "¥0.00",
    paidAmount: "¥120,000.00",
    documentSource: "线下",
    creator: "周敏",
    prepaymentAllocated: "¥120,000.00",
    rebateAmount: "¥0.00",
  },
  {
    code: "XSDD-202608-02761",
    status: "已完成",
    contractSituation: "-",
    budgetCode: "-",
    customer: "成都启明科技有限公司",
    businessType: "FA-以销定采",
    businessUnit: "政企业务部",
    salesman: "李然",
    billTime: 0,
    contractCode: "-",
    department: "销售部",
    created: "2026-08-19 09:42",
    invoiceType: "普票",
    amount: "¥186,000.00",
    outboundAmount: "¥186,000.00",
    invoiceAmount: "¥186,000.00",
    paidAmount: "¥186,000.00",
    documentSource: "线上",
    creator: "李然",
    prepaymentAllocated: "¥0.00",
    rebateAmount: "¥0.00",
  },
]);
const purchaseOrderRows = ref([
  {
    code: "CGDD-202608-00103",
    isFrameworkAgreement: 0, isContractApproved: 1, isConfidential: 0,
    contractAddress: "演示合同评审链接-CGHT-202608-00192", contractName: "采购合同示例",
    signTime: "2026-08-20", contractRemark: "演示保存的合同备注",
    contractSituation: "系统生成合同",
    directDelivery: "否",
    status: "待入库",
    budgetCode: "YSGL-202608-02660",
    businessType: "产品导向分销",
    entity: "四川科瑞供应链管理有限公司",
    supplier: "成都星海科技有限公司",
    purchaseOwner: "张晨",
    documentSource: "线下",
    creator: "张晨",
    created: "2026-08-20 14:30",
    saleOwner: "李然",
    billTime: 30,
    contractCode: "CGHT-202608-00192",
    amount: "¥299,000.00",
    priceProtection: "¥3,200.00",
    discount: "¥0.00",
    inboundAmount: "¥0.00",
    invoiceAmount: "¥0.00",
    paidAmount: "¥0.00",
    payStatus: "未付款",
  },
  {
    code: "CGDD-202608-00098",
    contractSituation: "上传合同",
    directDelivery: "是",
    status: "入库中",
    budgetCode: "YSGL-202608-02658",
    businessType: "FA-以销定采",
    entity: "四川科瑞供应链管理有限公司",
    supplier: "四川智联商贸有限公司",
    purchaseOwner: "周敏",
    documentSource: "线上",
    creator: "周敏",
    created: "2026-08-18 10:15",
    saleOwner: "周敏",
    billTime: 45,
    contractCode: "CGHT-202608-00186",
    amount: "¥426,000.00",
    priceProtection: "¥0.00",
    discount: "¥2,000.00",
    inboundAmount: "¥218,000.00",
    invoiceAmount: "¥218,000.00",
    paidAmount: "¥120,000.00",
    payStatus: "部分付款",
  },
  {
    code: "CGDD-202608-00071",
    contractSituation: "-",
    directDelivery: "否",
    status: "完成",
    budgetCode: "-",
    businessType: "B类",
    entity: "四川科瑞供应链管理有限公司",
    supplier: "成都云帆数码有限公司",
    purchaseOwner: "李然",
    documentSource: "线下",
    creator: "李然",
    created: "2026-08-12 09:40",
    saleOwner: "张晨",
    billTime: 0,
    contractCode: "-",
    amount: "¥88,000.00",
    priceProtection: "¥0.00",
    discount: "¥0.00",
    inboundAmount: "¥88,000.00",
    invoiceAmount: "¥88,000.00",
    paidAmount: "¥88,000.00",
    payStatus: "已付款",
  },
]);
const tabs = ref([{ key: "list", title: "分销产品预算", closable: false }]);
const activeTab = ref("list"),
  activeView = ref("list"),
  mode = ref(""),
  activeSection = ref("basic");
const keyword = ref(""),
  listStatus = ref("全部"),
  approvalTab = ref("pending"),
  relatedTab = ref("sale"),
  approvalComment = ref("");
const approvalDecision = ref("approve");
const approvalOperationRemark = ref("");
const approvalSubmitting = ref(false);
const approvalReturnNodeRows = reactive([
  { selected: true, order: "01", name: "提交审批", approver: "代莉", opinion: "-" },
  { selected: true, order: "02", name: "合同金额审核", approver: "管理员", opinion: "-" },
  { selected: true, order: "03", name: "账期与结算审核", approver: "代莉", opinion: "-" },
  { selected: true, order: "04", name: "业务负责人审批", approver: "谢利娟", opinion: "-" },
  { selected: true, order: "05", name: "财务负责人审批", approver: "陈雯", opinion: "-" },
]);
const approvalDiscussionComment = ref("");
const flatApprovalNodes = [
  {
    order: "01",
    name: "业务部门初审",
    approver: "李明 · 销售主管",
    status: "done",
    time: "2026-08-21 09:56",
  },
  {
    order: "02",
    name: "业务部门复审",
    approver: "王伟 · 销售总监",
    status: "done",
    time: "2026-08-21 10:06",
  },
  {
    order: "03",
    name: "风控审批",
    approver: "赵倩 · 风控经理",
    status: "done",
    time: "2026-08-21 10:18",
  },
  {
    order: "04",
    name: "财务BP审批",
    approver: "当前用户 · 财务BP",
    status: "active",
  },
  {
    order: "05",
    name: "合同风险审核",
    approver: "陈晨 / 刘静",
    status: "waiting",
  },
  {
    order: "06",
    name: "财务分管领导",
    approver: "孙强 · 财务总监",
    status: "waiting",
  },
  {
    order: "07",
    name: "总裁审批",
    approver: "周总 · 总裁办",
    status: "waiting",
  },
];
const approvalComments = ref([
  {
    user: "赵倩",
    role: "风控经理",
    time: "2026-08-21 10:18",
    content: "客户信用及资金占用情况正常，同意。",
    reply: null,
  },
  {
    user: "王伟",
    role: "销售总监",
    time: "2026-08-21 10:06",
    content: "请补充商品价格依据，便于复核毛利测算。",
    reply: {
      user: "张晨",
      content: "价格依据已经补充到附件与说明模块。",
    },
  },
]);
const approvalProgressRows = [
  { name: "提交审批", approver: "代莉", result: "提交", opinion: "-", time: "2026-08-24 13:58:17" },
  { name: "订单总额小于10000-1", approver: "代莉", result: "审核通过", opinion: "金额及商品价格已核对", time: "2026-08-24 13:58:30" },
  { name: "抄送", approver: "代莉、管理员", result: "抄送", opinion: "流程配置抄送", time: "2026-08-24 13:58:31", eventType: "cc" },
  { name: "订单总额小于10000-3", approver: "管理员", result: "审核通过", opinion: "未发现异常", time: "2026-08-24 13:58:40" },
  { name: "抄送", approver: "代莉", result: "抄送", opinion: "流程配置抄送", time: "2026-08-24 13:58:40", eventType: "cc" },
  { name: "订单总额大于5000-1", approver: "代莉", result: "审核通过", opinion: "用户已审批过此流程，自动审核通过", time: "2026-08-24 13:58:40" },
  { name: "订单总额大于5000-自动审批", approver: "代莉", result: "自动通过", opinion: "自动审核条件：订单总额大于5000", time: "2026-08-24 13:58:40" },
  { name: "抄送", approver: "管理员", result: "抄送", opinion: "流程配置抄送", time: "2026-08-24 13:58:41", eventType: "cc" },
  { name: "订单总额大于5000", approver: "陶志选", result: "审核通过", opinion: "用户已审批过此流程，自动审核通过", time: "2026-08-24 13:58:41" },
  { name: "并行审批", approver: "", result: "1/3已完成", opinion: "任一审批人驳回，则该并行节点整体驳回", time: "", group: true, summary: "任一驳回，整体驳回" },
  { name: "财务负责人审批", approver: "陶志选", result: "审核通过", opinion: "金额和账期无异常", time: "2026-08-24 14:02:16", parallelChild: true },
  { name: "业务负责人审批", approver: "代莉", result: "审批中", opinion: "-", time: "-", parallelChild: true },
  { name: "风控负责人审批", approver: "管理员", result: "待处理", opinion: "-", time: "-", parallelChild: true },
];
const approvalFilters = reactive({
  businessType: "",
  department: "",
  dateRange: [],
  keyword: "",
});
const approvalBusinessTypes = [
  "分销产品预算",
  "销售订单",
  "采购订单",
  "销售合同",
  "采购合同",
];
const approvalDepartments = ["销售部", "采购部", "财务部", "供应链部"];
const dirty = ref(false),
  showCloseConfirm = ref(false),
  closingKey = ref(""),
  auditDialog = ref(""),
  scrollArea = ref();
const attachmentsExpanded = ref(false);
const flowControlCollapsed = ref(false);
const contractWorkbenchCollapsed = ref(false);
const budgetChangePreviewVisible = ref(false);
const budgetChangePreviewReadonly = ref(false);
const budgetChangeReason = ref("采购数量与采销价格调整");
const contractChangeWorkbenchCollapsed = ref(false);
const contractChangeScrollArea = ref();
const currentContractChangeModule = ref("contract-change-reason");
const contractChangeImpactTab = ref("order");
const productDialogVisible = ref(false),
  productTableRef = ref(),
  productSelection = ref([]);
const advancedSearchVisible = ref(false),
  modificationVisible = ref(false),
  pendingContractVisible = ref(false),
  contractPreconditionVisible = ref(false),
  contractCreateVisible = ref(false);
const contractArchiveVisible = ref(false);
const frameworkAgreementVisible = ref(false);
const contractArchiveTarget = ref(null);
const contractArchiveTypes = [
  { value: "contractScan", label: "合同扫描件" },
  { value: "contractPaper", label: "合同纸质件" },
  { value: "signScan", label: "签收单扫描件" },
  { value: "signPaper", label: "签收单纸质件" },
];
const contractArchiveForm = reactive({
  type: "contractScan",
  status: "待归档",
  operator: "张晨",
  date: "2026-08-25",
  attachment: "",
  remark: "",
});
const isScanArchiveType = computed(() =>
  ["contractScan", "signScan"].includes(contractArchiveForm.type),
);
const contractArchiveHistory = ref({
  contractScan: [
    {
      time: "2026-08-23 09:30",
      operator: "张晨",
      attachment: "CGHT-202608-00192-盖章扫描件.pdf",
      remark: "双方盖章版本已归档",
    },
    {
      time: "2026-08-21 16:42",
      operator: "李然",
      attachment: "CGHT-202608-00192-初次扫描件.pdf",
      remark: "首次上传扫描版本",
    },
  ],
  contractPaper: [],
  signScan: [
    {
      time: "2026-08-23 10:15",
      operator: "周敏",
      attachment: "合同签收单-扫描件.pdf",
      remark: "签收单扫描件已核对",
    },
  ],
  signPaper: [],
});
const currentArchiveHistory = computed(
  () => contractArchiveHistory.value[contractArchiveForm.type] || [],
);
const advancedFilters = reactive({
  code: "",
  owner: "",
  supplier: "",
  type: "",
  status: "",
  dateRange: [],
});
const modificationBudget = ref(null);
const modificationRecords = ref([]);
const budgetPreviewContractGroups = ref([
  {
    key: "purchase",
    title: "通知采购专员变更采购合同",
    tip: "1个商品涉及已关联采购合同变更",
    selected: true,
    required: true,
    products: [
      {
        skuCode: "TP-X1C-U7-32-1T",
        skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB / 黑色",
        contracts: ["CT-20250716-032", "CT-20250716-041"],
        selectedContracts: ["CT-20250716-041"],
      },
    ],
  },
  {
    key: "sales",
    title: "通知销售专员变更销售合同",
    tip: "2个商品涉及已关联销售合同变更",
    selected: true,
    required: true,
    products: [
      {
        skuCode: "TP-X1C-U7-32-1T",
        skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB / 黑色",
        contracts: ["ST-20250718-015"],
        selectedContracts: ["ST-20250718-015"],
      },
      {
        skuCode: "TB16-U5-32-1T",
        skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB / 灰色",
        contracts: ["ST-20250718-022"],
        selectedContracts: ["ST-20250718-022"],
      },
    ],
  },
]);
const budgetChangeSummaryPreview = ref([
  { field: "预计销售收入", before: "¥356,000.00", after: "¥343,600.00", delta: "-¥12,400.00" },
  { field: "预计采购成本", before: "¥299,000.00", after: "¥286,600.00", delta: "-¥12,400.00" },
  { field: "预提价保、奖励总额", before: "¥4,900.00", after: "¥4,900.00", delta: "¥0.00" },
  { field: "预计月均毛利率", before: "17.39%", after: "16.55%", delta: "-0.84%" },
  { field: "预期毛利率", before: "17.39%", after: "16.55%", delta: "-0.84%" },
  { field: "预计毛利", before: "¥61,900.00", after: "¥56,800.00", delta: "-¥5,100.00" },
]);
const contractChangeReason = ref("根据预算修改结果调整合同商品数量及价格");
const contractChangeFileMode = ref("upload");
const contractChangeContractCode = ref("CGHT-202608-00192-BG01");
const contractChangeTerms = reactive({
  taxRate: "13%",
  payWay: "货到付款",
  settlement: "到货验收后30个工作日内支付100%货款",
  billTime: "30",
  paymentDate: "2026-09-20",
});
const contractChangeFullInfoExpanded = ref([]);
const contractChangeOtherFiles = ref([]);
const activeBudgetChangeRecord = ref("YSGX-202609-00002");
const contractBudgetChangeRecords = ref([
  {
    title: "变更记录一",
    code: "YSGX-202609-00002",
    changedAt: "2026-09-11 09:42",
    applicant: "张晨",
    goodsCount: 2,
    reason: "根据最新采销价格调整外采数量及单价",
    summary: [
      { field: "预计销售收入", before: "¥356,000.00", after: "¥343,600.00", delta: "-¥12,400.00" },
      { field: "预计采购成本", before: "¥299,000.00", after: "¥286,600.00", delta: "-¥12,400.00" },
      { field: "预提价保、奖励总额", before: "¥4,900.00", after: "¥4,900.00", delta: "¥0.00" },
      { field: "预计月均毛利率", before: "17.39%", after: "16.55%", delta: "-0.84%" },
      { field: "预期毛利率", before: "17.39%", after: "16.55%", delta: "-0.84%" },
      { field: "预计毛利", before: "¥61,900.00", after: "¥56,800.00", delta: "-¥5,100.00" },
    ],
    goods: [
      {
        changeType: "修改", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", purchaseQuantity: 28, purchasePrice: "¥10,900", stockQuantity: 0, salePrice: "¥13,200" },
          { valueType: "新", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", purchaseQuantity: 30, purchasePrice: "¥10,800", stockQuantity: 0, salePrice: "¥13,200" },
        ],
      },
      {
        changeType: "修改", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", purchaseQuantity: 12, purchasePrice: "¥8,200", stockQuantity: 2, salePrice: "¥9,400" },
          { valueType: "新", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", purchaseQuantity: 12, purchasePrice: "¥8,200", stockQuantity: 2, salePrice: "¥9,200" },
        ],
      },
    ],
  },
  {
    title: "变更记录二",
    code: "YSGX-202609-00001",
    changedAt: "2026-09-08 16:20",
    applicant: "李然",
    goodsCount: 1,
    reason: "根据客户确认数量调整销售计划",
    summary: [
      { field: "预计销售收入", before: "¥352,000.00", after: "¥356,000.00", delta: "+¥4,000.00" },
      { field: "预计采购成本", before: "¥295,000.00", after: "¥299,000.00", delta: "+¥4,000.00" },
      { field: "预计毛利", before: "¥61,900.00", after: "¥61,900.00", delta: "¥0.00" },
    ],
    goods: [
      {
        changeType: "修改", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", purchaseQuantity: 12, purchasePrice: "¥8,200", stockQuantity: 0, salePrice: "¥9,400" },
          { valueType: "新", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", purchaseQuantity: 12, purchasePrice: "¥8,200", stockQuantity: 2, salePrice: "¥9,400" },
        ],
      },
    ],
  },
]);
function budgetRecordGoodsRows(record) {
  return (record.goods || []).flatMap((product) =>
    product.rows.map((row, rowIndex) => ({
      ...row,
      productChangeType: product.changeType,
      spuName: product.spuName,
      skuName: product.skuName,
      mergeFirst: rowIndex === 0,
      mergeSpan: product.rows.length,
    })),
  );
}
function budgetRecordGoodsSpanMethod({ row, columnIndex }) {
  if (![0, 2, 3].includes(columnIndex)) return [1, 1];
  return row.mergeFirst ? [row.mergeSpan, 1] : [0, 0];
}
function contractHistoryGoodsRows(record) {
  return (record.goodsChanges || []).flatMap((product) => {
    const [before = {}, after = {}] = product.rows || [];
    const changedFields = Object.keys({ ...before, ...after }).filter(
      (field) => field !== "valueType" && before[field] !== after[field],
    );
    return (product.rows || []).map((row, rowIndex) => ({
      ...row,
      productChangeType: product.changeType,
      mergeFirst: rowIndex === 0,
      mergeSpan: product.rows.length,
      changedFields,
    }));
  });
}
function contractHistoryGoodsSpanMethod({ row, columnIndex }) {
  if (columnIndex !== 0) return [1, 1];
  return row.mergeFirst ? [row.mergeSpan, 1] : [0, 0];
}
function contractHistoryGoodsCellClassName({ row, column }) {
  return row.changedFields?.includes(column.property) ? "contract-history-changed-cell" : "";
}
const contractChangeFiles = ref([
  {
    name: "原采购合同-V1.pdf",
    size: "2.6 MB",
    version: "V1",
    companyTemplate: "是",
    sealConfigured: true,
    sealCount: 2,
    source: "原合同文件",
  },
  {
    name: "采购合同变更文件-BG01.pdf",
    size: "2.8 MB",
    version: "V2",
    companyTemplate: "否",
    sealConfigured: true,
    sealCount: 2,
    source: "本次变更文件",
  },
]);
const contractChangeSeal = reactive({
  printingMethod: "电子用印",
  printingSituation: "双方用印",
  sealRequirements: "合同专用章",
  otherSealRemark: "",
  autoSeal: true,
  autoCreateSaleOrder: true,
  needMail: false,
  receiveInfo: "",
});
const contractChangeGoods = ref([
  {
    id: 1,
    changeType: "修改",
    spuName: "ThinkPad X1 笔记本",
    skuCode: "TP-X1C-U7-32-1T",
    skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
    specModel: "Ultra 7 / 32G / 1TB / 黑色",
    originalQuantity: 28,
    quantity: 30,
    originalPrice: 10900,
    price: 10800,
    limitPrice: "¥12,800.00",
    externalPurchaseQuantity: 28,
    currentStockQuantity: 0,
    usedStockQuantity: 0,
    stockUnitCost: "¥0.00",
    priceProtection: "¥0.00",
    priceProtectionDate: "—",
    deliveryOrderMode: "自动生成",
    partialOutboundAllowed: "不允许",
    outboundWarehouse: "成都中心仓",
    isNew: false,
  },
  {
    id: 2,
    changeType: "新增",
    spuName: "ThinkBook 16+ 笔记本",
    skuCode: "TB16-U5-32-1T",
    skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
    specModel: "Ultra 5 / 32G / 1TB / 灰色",
    originalQuantity: 0,
    quantity: 2,
    originalPrice: 0,
    price: 9800,
    limitPrice: "¥9,200.00",
    externalPurchaseQuantity: 0,
    currentStockQuantity: 6,
    usedStockQuantity: 2,
    stockUnitCost: "¥8,100.00",
    priceProtection: "¥100.00",
    priceProtectionDate: "2026-10-15",
    deliveryOrderMode: "自动生成",
    partialOutboundAllowed: "不允许",
    outboundWarehouse: "成都中心仓",
    isNew: true,
  },
]);
const activeContractHistoryRecord = ref("");
const contractChangeRecords = ref([
  {
    code: "HTBG-202609-00001",
    changeSealStatus: "未用印",
    sourceContractCode: "CGHT-202608-00192",
    changedContractCode: "CGHT-202608-00192-BG01",
    status: "审批中",
    applicant: "张晨",
    appliedAt: "2026-09-11 10:30",
    operator: "张晨",
    operatedAt: "2026-09-11 10:30",
    beforeAmount: "¥380,000.00",
    adjustmentAmount: "-¥36,400.00",
    afterAmount: "¥343,600.00",
    changedGoodsCount: 2,
    effectiveAt: "—",
    originalSignedAmount: "¥380,000.00",
    fieldChanges: [
      { field: "合同税率", before: "13%", after: "13%", delta: "0%" },
      { field: "合同总金额（含税）", before: "¥380,000.00", after: "¥343,600.00", delta: "-¥36,400.00" },
      { field: "合同总金额（不含税）", before: "¥336,283.19", after: "¥304,070.80", delta: "-¥32,212.39" },
    ],
    goodsChanges: [
      {
        changeType: "修改",
        spuName: "ThinkPad X1 笔记本",
        skuCode: "TP-X1C-U7-32-1T",
        skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", specModel: "Ultra 7 / 32G / 1TB / 黑色", firstInboundAt: "2026-08-10", turnover: 2, goodsStatus: "入库小于30天，暂未销售", quantity: 28, lastPurchasePrice: "¥10,900.00", purchasePrice: "¥10,900.00", salePrice: "¥13,200.00", amount: "¥305,200.00", inventoryQuantity: 10 },
          { valueType: "新", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", specModel: "Ultra 7 / 32G / 1TB / 黑色", firstInboundAt: "2026-08-10", turnover: 2, goodsStatus: "入库小于30天，暂未销售", quantity: 30, lastPurchasePrice: "¥10,900.00", purchasePrice: "¥10,800.00", salePrice: "¥13,200.00", amount: "¥324,000.00", inventoryQuantity: 10 },
        ],
      },
      {
        changeType: "修改",
        spuName: "ThinkBook 16+ 笔记本",
        skuCode: "TB16-U5-32-1T",
        skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", specModel: "Ultra 5 / 32G / 1TB / 灰色", firstInboundAt: "2026-08-12", turnover: 1, goodsStatus: "正常", quantity: 8, lastPurchasePrice: "¥8,200.00", purchasePrice: "¥8,200.00", salePrice: "¥9,400.00", amount: "¥65,600.00", inventoryQuantity: 2 },
          { valueType: "新", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", specModel: "Ultra 5 / 32G / 1TB / 灰色", firstInboundAt: "2026-08-12", turnover: 1, goodsStatus: "正常", quantity: 2, lastPurchasePrice: "¥8,200.00", purchasePrice: "¥9,800.00", salePrice: "¥9,400.00", amount: "¥19,600.00", inventoryQuantity: 2 },
        ],
      },
    ],
  },
  {
    code: "HTBG-202608-00009",
    sourceContractCode: "CGHT-202608-00192",
    changedContractCode: "CGHT-202608-00192-BG00",
    status: "已生效",
    applicant: "李然",
    appliedAt: "2026-08-28 14:16",
    operator: "李然",
    operatedAt: "2026-08-29 09:25",
    beforeAmount: "¥372,000.00",
    adjustmentAmount: "+¥8,000.00",
    afterAmount: "¥380,000.00",
    changedGoodsCount: 1,
    effectiveAt: "2026-08-29 09:25",
    originalSignedAmount: "¥372,000.00",
    fieldChanges: [
      { field: "合同总金额（含税）", before: "¥372,000.00", after: "¥380,000.00", delta: "+¥8,000.00" },
      { field: "合同总金额（不含税）", before: "¥329,203.54", after: "¥336,283.19", delta: "+¥7,079.65" },
    ],
    goodsChanges: [
      {
        changeType: "修改",
        spuName: "ThinkPad X1 笔记本",
        skuCode: "TP-X1C-U7-32-1T",
        skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", specModel: "Ultra 7 / 32G / 1TB / 黑色", firstInboundAt: "2026-08-10", turnover: 2, goodsStatus: "正常", quantity: 27, lastPurchasePrice: "¥10,900.00", purchasePrice: "¥10,900.00", salePrice: "¥13,200.00", amount: "¥294,300.00", inventoryQuantity: 8 },
          { valueType: "新", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", specModel: "Ultra 7 / 32G / 1TB / 黑色", firstInboundAt: "2026-08-10", turnover: 2, goodsStatus: "正常", quantity: 28, lastPurchasePrice: "¥10,900.00", purchasePrice: "¥10,900.00", salePrice: "¥13,200.00", amount: "¥305,200.00", inventoryQuantity: 8 },
        ],
      },
    ],
  },
  {
    code: "HTBG-202609-00002",
    changeSealStatus: "已用印",
    sourceContractCode: "XSHT-202608-00021",
    changedContractCode: "XSHT-202608-00021-BG01",
    status: "已生效",
    applicant: "王芳",
    appliedAt: "2026-09-12 15:20",
    operator: "王芳",
    operatedAt: "2026-09-13 10:05",
    beforeAmount: "¥356,000.00",
    adjustmentAmount: "-¥12,400.00",
    afterAmount: "¥343,600.00",
    changedGoodsCount: 2,
    effectiveAt: "2026-09-13 10:05",
    originalSignedAmount: "¥356,000.00",
    fieldChanges: [
      { field: "合同税率", before: "13%", after: "13%", delta: "0%" },
      { field: "合同总金额（含税）", before: "¥356,000.00", after: "¥343,600.00", delta: "-¥12,400.00" },
      { field: "合同总金额（不含税）", before: "¥315,044.25", after: "¥304,070.80", delta: "-¥10,973.45" },
    ],
    goodsChanges: [
      {
        changeType: "修改",
        spuName: "ThinkPad X1 笔记本",
        skuCode: "TP-X1C-U7-32-1T",
        skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", specModel: "Ultra 7 / 32G / 1TB / 黑色", firstInboundAt: "2026-08-10", turnover: 2, goodsStatus: "正常", quantity: 28, lastPurchasePrice: "¥10,900.00", purchasePrice: "¥10,900.00", salePrice: "¥13,200.00", amount: "¥369,600.00", inventoryQuantity: 10 },
          { valueType: "新", spuName: "ThinkPad X1 笔记本", skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB", specModel: "Ultra 7 / 32G / 1TB / 黑色", firstInboundAt: "2026-08-10", turnover: 2, goodsStatus: "正常", quantity: 26, lastPurchasePrice: "¥10,900.00", purchasePrice: "¥10,900.00", salePrice: "¥13,200.00", amount: "¥343,200.00", inventoryQuantity: 10 },
        ],
      },
      {
        changeType: "修改",
        spuName: "ThinkBook 16+ 笔记本",
        skuCode: "TB16-U5-32-1T",
        skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
        rows: [
          { valueType: "原", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", specModel: "Ultra 5 / 32G / 1TB / 灰色", firstInboundAt: "2026-08-12", turnover: 1, goodsStatus: "正常", quantity: 12, lastPurchasePrice: "¥8,200.00", purchasePrice: "¥8,200.00", salePrice: "¥9,400.00", amount: "¥112,800.00", inventoryQuantity: 2 },
          { valueType: "新", spuName: "ThinkBook 16+ 笔记本", skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB", specModel: "Ultra 5 / 32G / 1TB / 灰色", firstInboundAt: "2026-08-12", turnover: 1, goodsStatus: "正常", quantity: 12, lastPurchasePrice: "¥8,200.00", purchasePrice: "¥8,200.00", salePrice: "¥9,200.00", amount: "¥110,400.00", inventoryQuantity: 2 },
        ],
      },
    ],
  },
]);
const pendingContracts = ref([
  {
    budgetCode: "YSGL-202608-02658",
    contractType: "采购合同",
    enterprise: "四川智联商贸有限公司",
    created: "2026-08-22 15:20",
  },
  {
    budgetCode: "YSGL-202608-02658",
    contractType: "销售合同",
    enterprise: "重庆恒信贸易有限公司",
    created: "2026-08-22 16:05",
  },
]);
const contractKeyword = ref(""),
  contractTypeFilter = ref(""),
  contractDocumentTypeFilter = ref(""),
  contractStatusFilter = ref(""),
  contractPageMode = ref("create");
const contractScrollArea = ref();
const contractDetailScrollArea = ref();
const currentContractModule = ref("contract-basic-section");
const currentContractDetailModule = ref(0);
const contractRows = ref([
  {
    code: "HTBG-202609-00001",
    changeSealStatus: "未用印",
    sourceContractCode: "CGHT-202608-00192",
    documentType: "change",
    documentTypeLabel: "变更合同",
    billTime: 30,
    type: "purchase",
    typeLabel: "采购合同",
    contractMode: "change",
    enterprise: "四川智联商贸有限公司",
    budgetCode: "YSGL-202608-02658",
    orderCode: "CGDD-202608-00103",
    amount: "¥343,600.00",
    changeBeforeAmount: "¥380,000.00",
    changeAfterAmount: "¥343,600.00",
    changeAdjustmentAmount: "-¥36,400.00",
    changedGoodsCount: 2,
    originalSignedAmount: "¥380,000.00",
    appliedAt: "2026-09-11 10:30",
    effectiveAt: "—",
    owner: "张晨",
    status: "审批中",
    created: "2026-09-11 10:30",
  },
  {
    code: "CGHT-202608-00192",
    billTime: 30,
    type: "purchase",
    typeLabel: "采购合同",
    contractMode: "generated",
    enterprise: "四川智联商贸有限公司",
    budgetCode: "YSGL-202608-02658",
    orderCode: "CGDD-202608-00103",
    amount: "¥380,000.00",
    needMail: true,
    receiveInfo: "王经理 / 13800000000 / 成都市高新区天府大道",
    owner: "张晨",
    status: "已生效",
    sealStatus: "已用印",
    created: "2026-08-20 14:30",
  },
  {
    code: "HTBG-202609-00002",
    changeSealStatus: "已用印",
    sourceContractCode: "XSHT-202608-00021",
    documentType: "change",
    documentTypeLabel: "变更合同",
    billTime: 30,
    type: "sale",
    typeLabel: "销售合同",
    contractMode: "change",
    goodsSource: "budget",
    enterprise: "成都启航科技有限公司",
    budgetCode: "YSGL-202608-02660",
    orderCode: "-",
    amount: "¥343,600.00",
    changeBeforeAmount: "¥356,000.00",
    changeAfterAmount: "¥343,600.00",
    changeAdjustmentAmount: "-¥12,400.00",
    changedGoodsCount: 2,
    originalSignedAmount: "¥356,000.00",
    appliedAt: "2026-09-12 15:20",
    effectiveAt: "2026-09-13 10:05",
    owner: "王芳",
    status: "已生效",
    created: "2026-09-12 15:20",
  },
  {
    code: "XSHT-202608-00018",
    billTime: 30,
    type: "sale",
    typeLabel: "销售合同",
    contractMode: "upload",
    goodsSource: "salesOrder",
    enterprise: "重庆恒信贸易有限公司",
    budgetCode: "YSGL-202608-02658",
    orderCode: "XSDD-202608-00286",
    amount: "¥428,000.00",
    autoCreateSaleOrder: true,
    owner: "李然",
    status: "审批中",
    sealStatus: "待用印",
    created: "2026-08-22 10:16",
  },
  {
    code: "XSHT-202608-00020",
    billTime: 30,
    type: "sale",
    typeLabel: "销售合同",
    contractMode: "generated",
    goodsSource: "salesOrder",
    enterprise: "成都星海科技有限公司",
    budgetCode: "YSGL-202608-02660",
    orderCode: "XSDD-202608-02816",
    amount: "¥356,000.00",
    autoCreateSaleOrder: false,
    shippingAddressList: [
      { contact: "张三", phone: "18425652358", provinceCityDistrict: "四川省 / 成都市 / 高新区", receiveAddress: "天府大道" },
    ],
    needMail: false,
    receiveInfo: "",
    owner: "张晨",
    status: "已生效",
    sealStatus: "已用印",
    created: "2026-08-23 16:40",
  },
  {
    code: "CGHT-草稿-00007",
    billTime: 30,
    type: "purchase",
    typeLabel: "采购合同",
    contractMode: "framework",
    frameworkCode: "KJXY-2026-0086",
    enterprise: "成都云帆数码有限公司",
    budgetCode: "YSGL-202608-02651",
    orderCode: "-",
    amount: "¥186,000.00",
    owner: "周敏",
    status: "待提交",
    sealStatus: "未申请",
    created: "2026-08-23 11:10",
  },
  {
    code: "XSHT-202608-00021",
    billTime: 30,
    type: "sale",
    typeLabel: "销售合同",
    contractMode: "generated",
    goodsSource: "budget",
    enterprise: "成都启航科技有限公司",
    budgetCode: "YSGL-202608-02660",
    orderCode: "-",
    amount: "¥343,600.00",
    autoCreateSaleOrder: true,
    shippingAddressList: [
      { contact: "张三", phone: "18425652358", provinceCityDistrict: "北京市 / 北京市 / 朝阳区", receiveAddress: "三里乡" },
      { contact: "王经理", phone: "13800000000", provinceCityDistrict: "四川省 / 成都市 / 高新区", receiveAddress: "天府大道" },
    ],
    originalSignedAmount: "¥356,000.00",
    needMail: false,
    receiveInfo: "",
    hasChange: true,
    owner: "王芳",
    status: "已生效",
    sealStatus: "已用印",
    created: "2026-08-24 09:18",
  },
  {
    code: "XS-KJXY-2026-0012",
    billTime: 30,
    type: "sale",
    typeLabel: "销售框架协议",
    contractMode: "framework",
    frameworkCode: "XS-KJXY-2026-0012",
    enterprise: "重庆恒信贸易有限公司",
    budgetCode: "YSGL-202608-02658",
    orderCode: "-",
    amount: "¥0.00",
    owner: "李然",
    status: "已生效",
    sealStatus: "已用印",
    created: "2026-08-18 15:26",
  },
]);
const contractDraft = reactive({
  budget: null,
  type: "",
  typeLabel: "",
  passed: false,
  step: "base",
  contractMode: "generated",
  contractCode: "",
  responsible: "张晨",
  businessLine: "西南业务部",
  businessTags: ["重点业务"],
  billTime: 30,
  paymentDate: "2026-09-20",
  frameworkCode: "",
  signingLocation: "成都",
  taxRate: "13%",
  payWay: "货到付款",
  settlementTrigger: "甲方收到货物并验收合格通过",
  settlementPaymentMethod: "转账",
  settlementPercent: 100,
  printingMethod: "电子用印",
  printingSituation: "双方用印",
  sealRequirements: "合同专用章",
  otherSealRemark: "",
  autoSeal: true,
  deliveryDays: 7,
  deliveryTrigger: "合同生效",
  transportMethod: "物流运输",
  technicalServiceRequired: "不需要",
  address: "成都市高新区天府大道",
  contact: "王经理",
  phone: "13800000000",
  shippingAddressList: [
    { contact: "张三", phone: "18425652358", provinceCityDistrict: "北京市 / 北京市 / 朝阳区", receiveAddress: "三里乡" },
    { contact: "王经理", phone: "13800000000", provinceCityDistrict: "四川省 / 成都市 / 高新区", receiveAddress: "天府大道" },
  ],
  invoiceTrigger: "甲方支付全款",
  invoiceDays: 7,
  invoiceType: "专票",
  deliveryRequirement: "按销售订单约定交付",
  installationRequired: "不需要",
  installationProvider: "乙方",
  warrantyProvider: "厂商",
  warrantyTerms: "按厂商规定执行",
  technicalServiceRemark: "",
  needMail: false,
  receiveInfo: "",
  remark: "",
  autoCreateSaleOrder: true,
  createPurchaseOrder: true,
});
const contractPurchaseSourceIsSales = computed(() =>
  ["订单导向分销", "FA以销定采", "FA-以销定采", "项目A", "项目B", "A类", "B类"].includes(contractDraft.budget?.type),
);
const contractPurchaseSupplierLocked = computed(() =>
  !contractPurchaseSourceIsSales.value && Boolean(contractDraft.budget?.supplier),
);
const contractPurchaseOwnerLocked = computed(() =>
  !contractPurchaseSourceIsSales.value && Boolean(contractDraft.budget?.purchaseResponsiblePeople || contractDraft.budget?.owner),
);
const contractPurchaseSupplierOptions = computed(() =>
  [...new Set([contractDraft.enterprise, ...budgets.value.map(row => row.supplier)].filter(Boolean))],
);
const contractPurchaseOwnerOptions = computed(() =>
  [...new Set([contractDraft.responsible, ...budgets.value.map(row => row.purchaseResponsiblePeopleName || row.owner)].filter(Boolean))],
);
const contractFiles = ref([
  {
    name: "采购合同正文.pdf",
    size: "2.8 MB",
    companyTemplate: "是",
    sealConfigured: true,
    sealCount: 2,
    history: "V2",
    updateContent: "付款账期由30天调整为45天",
    aiChange: "识别到付款期限发生变化",
    counterpartySealed: "是",
  },
  {
    name: "商品清单.xlsx",
    size: "860 KB",
    companyTemplate: "否",
    sealConfigured: false,
    sealCount: 0,
    history: "V1",
    updateContent: "调整2项商品数量",
    aiChange: "商品数量与上一版本存在2处差异",
    counterpartySealed: "否",
  },
  {
    name: "合同变更文件.pdf",
    size: "1.2 MB",
    companyTemplate: "识别中",
    sealConfigured: true,
    sealCount: 1,
    history: "-",
    updateContent: "新增售后责任条款",
    aiChange: "识别中",
    counterpartySealed: "否",
  },
]);
const contractDetailOtherFiles = ref([
  { name: "合同商务条款补充说明.pdf", size: "680 KB" },
]);
const contractSignFiles = ref([
  { name: "合同签收单.pdf", uploader: "张晨", uploadedAt: "2026-08-22 16:20" },
]);
const contractArchiveRows = ref([
  {
    type: "合同扫描件归档",
    status: "已归档",
    operator: "张晨",
    date: "2026-08-23",
    attachment: "CGHT-202608-00192-盖章扫描件.pdf",
    remark: "双方盖章版本已归档",
  },
  {
    type: "合同纸质件归档",
    status: "待归档",
    operator: "-",
    date: "",
    attachment: "",
    remark: "",
  },
  {
    type: "签收单扫描件归档",
    status: "已归档",
    operator: "周敏",
    date: "2026-08-23",
    attachment: "合同签收单-扫描件.pdf",
    remark: "签收单扫描件已核对",
  },
  {
    type: "签收单纸质件归档",
    status: "待归档",
    operator: "-",
    date: "",
    attachment: "",
    remark: "",
  },
]);
const contractWorkingFiles = ref([]);
const contractOtherFiles = ref([]);
const orderProofFiles = ref([]);
const workingContractFiles = computed(() =>
  contractDraft.contractMode === "framework"
    ? orderProofFiles.value
    : contractWorkingFiles.value,
);
const downstreamTaskTab = ref("purchaseOrder");
const purchaseOrderTasks = ref([
  {
    status: "待执行",
    orderCode: "-",
    modifier: "张晨",
    modifiedAt: "2026-08-24 10:20",
    spu: "ThinkPad X1 笔记本",
    skuCode: "TP-X1C-U7-32-1T",
    lowFlow: true,
    sku: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
    price: "¥10,900.00",
    quantity: 20,
    warehouse: "成都中心仓",
  },
  {
    status: "待执行",
    orderCode: "-",
    modifier: "李然",
    modifiedAt: "2026-08-24 10:32",
    spu: "ThinkBook 16+ 笔记本",
    skuCode: "TB16-U5-32-1T",
    sku: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
    price: "¥8,100.00",
    quantity: 10,
    warehouse: "成都中心仓",
  },
]);
const orderDraft = reactive({
  budget: null,
  type: "",
  typeLabel: "",
  orderCode: "",
  entrySource: "list",
  businessType: "产品导向分销",
  creationMethod: "contract",
  documentSource: "线下",
  creator: "当前用户",
  createdAt: "—",
  budgetCode: "",
  contractCode: "",
  partyLabel: "客户",
  partyName: "成都星海科技有限公司",
  ownerLabel: "业务员",
  ownerName: "张晨",
  entity: "四川科瑞供应链管理有限公司",
  salesman: "张晨",
  purchaseOwner: "李然",
  department: "销售部",
  launchParty: "销售部门",
  businessTags: ["重点业务"],
  purchaseSalesman: "张晨",
  responsiblePerson: "李然",
  salesDurationDays: 30,
  hwShopConfigId: "",
  hwShopName: "",
  hwShopNo: "",
  businessLine: "西南业务部",
  billTime: 30,
  invoiceType: "专票",
  arrivalDate: "2026-09-15",
  deliveryDate: "2026-09-08",
  invoiceReturnDate: "2026-09-30",
  directDelivery: false,
  orderType: "普通采购订单",
  priceProtection: 0,
  discount: 0,
  autoSettlement: true,
  autoPaymentDraft: true,
  autoReceiptNotice: true,
  projectFollowup: false,
  supplierOrderCodes: ["PO-20260908001", "华为采购-成都-0908", "临时订单A/第一批"],
  tempType: "0",
  capitalOccupied: false,
  address: "成都市高新区天府大道",
  contact: "王经理",
  phone: "13800000000",
  province: "四川省 / 成都市 / 高新区",
  shippingAddressList: [
    { contact: "张三", phone: "18425652358", provinceCityDistrict: "北京市 / 北京市 / 朝阳区", receiveAddress: "三里乡" },
    { contact: "王经理", phone: "13800000000", provinceCityDistrict: "四川省 / 成都市 / 高新区", receiveAddress: "天府大道" },
  ],
  freightMode: "运费包邮",
  prepaymentAllocated: 0,
  rebateAmount: 0,
  substitute: false,
  contractSituation: "generated",
  frameworkCode: "KJXY-2026-0086",
  signatureLocation: "成都市高新区",
  contractTaxRate: "13%",
  paymentMethod: "款到发货",
  settlementTerms: "甲方付款后7日内发货，按实际验收数量结算。",
  settlementTrigger: "乙方发货",
  settlementPaymentMethod: "转账",
  settlementPercent: 100,
  expectedReceiptDate: "2026-09-20",
  invoiceTrigger: "甲方支付全款",
  invoiceDays: 7,
  deliveryTrigger: "合同生效",
  deliveryDays: 7,
  deliveryRequirement: "按订单指定地址分批交付",
  installationRequired: "不需要",
  installationProvider: "乙方",
  warrantyProvider: "厂商",
  warrantyTerms: "按厂商规定执行",
  technicalServiceRemark: "",
  printingMethod: "电子用印",
  printingSituation: "双方用印",
  sealRequirements: "合同专用章",
  otherSealRemark: "",
  autoSeal: true,
  needMail: false,
  receiveInfo: "",
  contractRemark: "",
  remark: "",
});
const supplierOrderCodesVisible = ref(false);
const supplierOrderCodesDraft = ref("");
const purchaseRelatedTab = ref("payment");
const orderValidationTriggered = ref(false);
function orderFollowupColumns(direction, kind) {
  const common = [["remark", "备注"], ["creator", "制单人"], ["created", "制单时间"]];
  const settlement = [
    ["code", "结算单号"], ["spu", "SPU"], ["sku", "SKU"], ["specModel", "配置说明"],
    ["invoiceType", "发票类型"], ["amount", "订单结算金额"], ["quantity", "数量"],
    ["orderPrice", "订单单价"], ["checkPrice", "对账单价"], ["difference", "对账差异"], ...common,
  ];
  const definitions = {
    payment: [["code", "付款/调款单号"], ["amount", "订单付款金额"], ["status", "付款单状态"], ["bank", "供应商开户银行"], ["account", "客户银行账号"], ["planDate", "计划到账日期"], ...common],
    receipt: [["code", "认款/调款单号"], ["amount", "订单收款金额"], ["status", "单据状态"], ["account", "收款账户"], ["method", "收款方式"], ["date", "到账日期"], ...common],
    settlement,
    invoice: direction === "purchase"
      ? [["code", "登记单号"], ["amount", "订单本次登记金额"], ["invoiceNo", "发票号码"], ["invoiceCode", "发票代码"], ["status", "单据状态"], ...common]
      : [["code", "开票单号"], ["amount", "订单本次开票金额"], ["invoiceTitle", "开票抬头"], ["taxNo", "税号"], ["status", "单据状态"], ...common],
    return: [["code", "退货单号"], ["spu", "SPU"], ["sku", "SKU"], ["specModel", "配置说明"], ["quantity", "申请退货数量"], [direction === "purchase" ? "outboundQuantity" : "inboundQuantity", direction === "purchase" ? "已出库数量" : "已入库数量"], ["price", "单价"], ["amount", "退货金额"], ["remark", "退货备注"], ["creator", "制单人"], ["created", "制单时间"]],
  };
  return definitions[kind].map(([prop, label]) => ({
    prop, label, width: ["spu", "sku", "specModel", "bank", "account", "invoiceTitle", "taxNo"].includes(prop) ? 180 : ["code", "created"].includes(prop) ? 170 : 140,
    money: ["amount", "price", "orderPrice", "checkPrice", "difference"].includes(prop),
  }));
}
const purchasePaymentDetails = ref([
  { code: "FKD-202609-0018", status: "已付款", amount: "¥100,000.00", planDate: "2026-09-12", bank: "中国建设银行成都高新支行", account: "6217 **** **** 8821", remark: "首期货款", creator: "张晨", created: "2026-09-08 10:30" },
  { code: "FKD-202609-0021", status: "待付款", amount: "¥199,000.00", planDate: "2026-09-30", bank: "中国建设银行成都高新支行", account: "6217 **** **** 8821", remark: "剩余货款", creator: "张晨", created: "2026-09-08 11:10" },
]);
const purchaseSettlementDetails = ref([
  { code: "JSD-202609-0006", status: "待确认", spu: "ThinkBook 16+ 笔记本", sku: "TB16-U5-32-1T", quantity: 10, orderPrice: "¥8,100.00", checkPrice: "¥8,100.00", difference: "¥0.00", amount: "¥81,000.00", invoiceType: "专票", creator: "张晨", created: "2026-09-08 11:20" },
]);
const purchaseInvoiceDetails = ref([
  { code: "JXDJ-1124", status: "待确认", invoiceNo: "8204520549020303", invoiceCode: "02", amount: "¥43.92", remark: "系统自动匹配生成", creator: "miya", created: "2026-09-08 11:34" },
]);
const saleReceiptDetails = ref([
  { code: "SKD-202609-0012", status: "已认领", amount: "¥71,200.00", date: "2026-09-12", creator: "周敏" },
  { code: "SKD-202609-0018", status: "待认领", amount: "¥35,600.00", date: "2026-09-18", creator: "周敏" },
]);
const saleSettlementDetails = ref([
  { code: "XSJS-202609-0008", status: "待确认", amount: "¥178,000.00", created: "2026-09-18 11:20" },
]);
const saleInvoiceDetails = ref([
  { code: "XXKP-202609-0005", invoiceNo: "24511000000018234567", amount: "¥120,000.00", status: "已开票" },
]);
const orderScrollArea = ref();
const currentOrderModule = ref("order-basic");
const orderWorkbenchCollapsed = ref(false);
const orderAttachmentsExpanded = ref(false);
const orderAttachmentFiles = ref([
  {
    uid: "order-attachment-1",
    name: "订单商务条款及交付要求确认附件（含补充说明与签收约定）.pdf",
    status: "success",
    sizeLabel: "2.8 MB",
  },
  {
    uid: "order-attachment-2",
    name: "合同附件.pdf",
    status: "success",
    sizeLabel: "860 KB",
  },
]);
const confirmedOrderBusinessType = ref("产品导向分销");
const confirmedOrderCreationMethod = ref("contract");
const confirmedOrderPartyName = ref("");
const purchaseSupplierProfiles = {
  四川智联商贸有限公司: {
    ownerName: "当前用户",
    purchaseSalesman: "当前用户",
    responsiblePerson: "当前用户",
    department: "采购部",
    businessLine: "西南业务部",
    billTime: 30,
    businessTags: ["重点业务"],
  },
  成都云帆数码有限公司: {
    ownerName: "李然",
    purchaseSalesman: "李然",
    responsiblePerson: "张晨",
    department: "采购部",
    businessLine: "西南业务部",
    billTime: 45,
    businessTags: ["渠道业务"],
  },
};
const budgetChangePanels = ref([]);
const budgetChangeBatches = [
  {
    id: "change-2",
    version: 2,
    status: "审批完成",
    user: "周敏",
    time: "2026-08-18 09:20",
    goodsChangeCount: 1,
    documentChanges: [
      {
        field: "预计销售收入",
        before: "¥498,000.00",
        after: "¥516,800.00",
        change: "+¥18,800.00",
        direction: "increase",
      },
      {
        field: "最长销售周期",
        before: "60天",
        after: "45天",
        change: "-15天",
        direction: "decrease",
      },
    ],
    goodsChanges: [
      {
        changeType: "修改",
        dataState: "原",
        spuName: "ThinkPad X1 笔记本",
        skuCode: "TP-X1C-U7-32-1T",
        skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
        purchaseQuantity: 20,
        purchasePrice: "¥10,900.00",
        stockQuantity: 0,
        stockCost: "¥0.00",
        salePrice: "¥13,200.00",
        priceProtectionDate: "-",
        reward: "¥0.00",
      },
      {
        changeType: "修改",
        dataState: "新",
        spuName: "ThinkPad X1 笔记本",
        skuCode: "TP-X1C-U7-32-1T",
        skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
        purchaseQuantity: 20,
        purchasePrice: "¥10,900.00",
        stockQuantity: 0,
        stockCost: "¥0.00",
        salePrice: "¥13,500.00",
        priceProtectionDate: "-",
        reward: "¥0.00",
      },
    ],
  },
  {
    id: "change-1",
    version: 1,
    status: "审批完成",
    user: "李然",
    time: "2026-08-12 14:35",
    goodsChangeCount: 1,
    documentChanges: [
      {
        field: "预计采购成本",
        before: "¥286,000.00",
        after: "¥299,000.00",
        change: "+¥13,000.00",
        direction: "increase",
      },
      {
        field: "预计毛利",
        before: "¥52,000.00",
        after: "¥57,000.00",
        change: "+¥5,000.00",
        direction: "increase",
      },
    ],
    goodsChanges: [
      {
        changeType: "修改",
        dataState: "原",
        spuName: "ThinkBook 16+ 笔记本",
        skuCode: "TB16-U5-32-1T",
        skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
        purchaseQuantity: 8,
        purchasePrice: "¥8,000.00",
        stockQuantity: 0,
        stockCost: "¥0.00",
        salePrice: "¥9,200.00",
        priceProtectionDate: "-",
        reward: "¥0.00",
      },
      {
        changeType: "修改",
        dataState: "新",
        spuName: "ThinkBook 16+ 笔记本",
        skuCode: "TB16-U5-32-1T",
        skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
        purchaseQuantity: 10,
        purchasePrice: "¥8,100.00",
        stockQuantity: 0,
        stockCost: "¥0.00",
        salePrice: "¥9,200.00",
        priceProtectionDate: "-",
        reward: "¥0.00",
      },
    ],
  },
];
const contractRelatedOrders = ref([]);
const contractChecks = ref([]);
const productFilters = reactive({
  keyword: "",
  businessUnit: "",
  inStockOnly: false,
});
const productOptions = ref([
  {
    spuName: "ThinkPad X1 笔记本",
    skuCode: "SKU-1001",
    skuName: "ThinkPad X1 Carbon i7/16G/512G",
    specModel: "i7-1360P / 16G / 512G SSD",
    businessUnit: "西南业务部",
    stock: 35,
    purchaseAmount: 8300,
    salePrice: 12000,
    saleCycle: 30,
  },
  {
    spuName: "戴尔 U2723 显示器",
    skuCode: "SKU-1002",
    skuName: "戴尔 U2723QE 4K 27寸",
    specModel: "27寸 / 4K / Type-C",
    businessUnit: "西南业务部",
    stock: 62,
    purchaseAmount: 3100,
    salePrice: 4500,
    saleCycle: 25,
  },
  {
    spuName: "罗技 MX 键鼠套装",
    skuCode: "SKU-1003",
    skuName: "罗技 MX Keys + MX Master 3",
    specModel: "无线蓝牙套装",
    businessUnit: "华东业务部",
    stock: 128,
    purchaseAmount: 950,
    salePrice: 1450,
    saleCycle: 20,
  },
  {
    spuName: "华为 MateBook 笔记本",
    skuCode: "SKU-1004",
    skuName: "MateBook 14s i5/16G/1T",
    specModel: "i5-13500H / 16G / 1T",
    businessUnit: "华东业务部",
    stock: 18,
    purchaseAmount: 5600,
    salePrice: 7999,
    saleCycle: 35,
  },
  {
    spuName: "爱普生 L15158 打印机",
    skuCode: "SKU-1005",
    skuName: "爱普生 L15158 A3彩色",
    specModel: "A3 / 彩色 / 墨仓式",
    businessUnit: "西南业务部",
    stock: 0,
    purchaseAmount: 8800,
    salePrice: 12800,
    saleCycle: 45,
  },
]);
const businessTypes = [
  "产品导向分销",
  "订单导向分销",
  "FA以销定采",
  "FA囤货",
  "项目A类",
  "项目B类",
];
const businessTypeCascaderOptions = [
  {
    value: "distribution",
    label: "分销业务",
    children: [
      { value: "产品导向分销", label: "产品导向分销" },
      { value: "订单导向分销", label: "订单导向分销" },
    ],
  },
  {
    value: "fa",
    label: "FA业务",
    children: [
      { value: "FA以销定采", label: "FA-以销定采" },
      { value: "FA囤货", label: "FA-囤货分销" },
    ],
  },
  {
    value: "project",
    label: "项目业务",
    children: [
      { value: "项目A", label: "项目A类" },
      { value: "项目B", label: "项目B类" },
    ],
  },
];
const businessTypeMeta = {
  产品导向分销: ["distribution", "分销业务", "产品导向分销"],
  订单导向分销: ["distribution", "分销业务", "订单导向分销"],
  FA以销定采: ["fa", "FA业务", "FA-以销定采"],
  FA囤货: ["fa", "FA业务", "FA-囤货分销"],
  项目A: ["project", "项目业务", "项目A类"],
  项目B: ["project", "项目业务", "项目B类"],
  项目A类: ["project", "项目业务", "项目A类"],
  项目B类: ["project", "项目业务", "项目B类"],
  "FA-以销定采": ["fa", "FA业务", "FA-以销定采"],
  "FA-囤货分销": ["fa", "FA业务", "FA-囤货分销"],
  A类: ["project", "项目业务", "项目A类"],
  B类: ["project", "项目业务", "项目B类"],
};
function businessTypeDisplay(type) {
  if (!type) return "—";
  const meta = businessTypeMeta[type];
  return meta ? `${meta[1]} / ${meta[2]}` : type;
}
const listColumns = [
  { prop: "code", label: "预算单编号", width: 150, fixed: "left" },
  { prop: "owner", label: "采购/销售责任人", width: 140 },
  { prop: "entity", label: "合同签署主体", width: 150 },
  { prop: "supplier", label: "供应商/客户", width: 180 },
  { prop: "type", label: "业务类型", width: 140 },
  { prop: "contractCode", label: "合同编号", width: 150 },
  { prop: "orderCode", label: "关联采/销订单", width: 150 },
  { prop: "contractEnterprise", label: "合同供应商/客户", width: 170 },
  { prop: "revenue", label: "预计销售收入", width: 140, align: "right" },
  { prop: "purchaseCost", label: "预计采购成本", width: 140, align: "right" },
  { prop: "margin", label: "预计毛利率", width: 120, align: "right" },
  { prop: "status", label: "状态", width: 110 },
  { prop: "paymentDate", label: "预计付款日期", width: 130 },
  { prop: "creator", label: "创建人", width: 100 },
  { prop: "department", label: "创建人所属部门", width: 150 },
  { prop: "created", label: "创建时间", width: 170 },
  { prop: "stockCost", label: "使用库存商品成本", width: 150, align: "right" },
  {
    prop: "priceProtection",
    label: "预计价保总额",
    width: 140,
    align: "right",
  },
  { prop: "grossProfit", label: "预计毛利", width: 120, align: "right" },
  { prop: "maxSaleCycle", label: "最长销售周期", width: 130 },
  { prop: "saleBillTime", label: "销售账期", width: 110 },
  { prop: "marketAnalysis", label: "市场环境说明", width: 150 },
  { prop: "remark", label: "其他说明", width: 130 },
  { prop: "profitDesc", label: "利润说明", width: 130 },
];
const businessTypeConfigs = {
  订单导向分销: {
    description: "以销定采，依据销售需求组织采购",
    fields: [{ key: "projectRebate", label: "是否属于项目后返行单", kind: "switch" }],
  },
  产品导向分销: {
    description: "围绕商品备货与预期销售进行预算",
    fields: [
      {
        key: "businessUnit",
        label: "业务单元",
        kind: "select",
        options: ["西南业务部", "华东业务部"],
        required: true,
      },
      {
        key: "marketEnvironment",
        label: "市场环境说明",
        kind: "select",
        options: ["价格稳定", "价格上涨", "价格下行", "其他"],
        required: true,
      },
      { key: "profitBackfill", label: "项目单毛利回补总额", kind: "number" },
    ],
  },
  FA囤货: {
    description: "FA备货场景，重点关注资金占用与库存周期",
    fields: [
      {
        key: "capitalOccupied",
        label: "是否占用资金",
        kind: "switch",
        required: true,
      },
    ],
  },
  FA以销定采: {
    description: "依据销售需求组织采购，强调销售来源与采购匹配",
    fields: [
      {
        key: "capitalOccupied",
        label: "是否占用资金",
        kind: "switch",
        required: true,
      },
    ],
  },
  项目A: {
    description: "项目型业务预算，字段按正式A类规则显示",
    fields: [],
  },
  项目B: {
    description: "对应代码中的B类，额外关注资金占用情况",
    fields: [
      {
        key: "capitalOccupied",
        label: "是否占用资金",
        kind: "switch",
        required: true,
      },
    ],
  },
};
const form = reactive({
  type: "产品导向分销",
  entity: "四川科瑞供应链管理有限公司",
  validDays: 60,
  supplier: "成都星海科技有限公司",
  owner: "张晨",
  arrival: "2026-09-08",
  payment: "2026-09-15",
  purchaseDays: 0,
  salesDays: 30,
  saleDays: 45,
  stockingDays: 15,
  profitDesc: "价格及毛利测算依据预算单",
  otherDescription: "",
  businessTags: ["重点业务"],
  supplement: "",
  dynamic: {},
  contractCode: "HT-202608-0018",
  contractEnterprise: "成都星海科技有限公司",
  signDate: "2026-08-20",
  contractEndDate: "2027-08-19",
  estimatedTotalPrice: "¥3,200.00",
  stockCost: "¥0.00",
});
const budgetBusinessPath = computed({
  get: () => {
    const meta = businessTypeMeta[form.type] || businessTypeMeta.产品导向分销;
    return [meta[0], form.type];
  },
  set: (value) => {
    if (value?.[1]) form.type = value[1];
  },
});
const currentTypeConfig = computed(
  () => businessTypeConfigs[form.type] || businessTypeConfigs.产品导向分销,
);
const isSalesBudgetType = computed(() =>
  ["订单导向分销", "FA以销定采", "FA-以销定采", "项目A", "项目B", "项目A类", "项目B类", "A类", "B类"].includes(form.type),
);
const isStockBudgetType = computed(() => !isSalesBudgetType.value);
const robotOrderSuppliers = ["大联想伙伴网", "联想", "追觅", "翰林汇"];
const isRobotOrderSupplier = computed(
  () => form.type === "产品导向分销" && robotOrderSuppliers.includes(form.supplier),
);
const budgetRobotFields = computed(() => {
  if (form.type !== "产品导向分销" || !form.dynamic.robotOrder) return [];
  if (["大联想伙伴网", "联想"].includes(form.supplier)) {
    return ["代理订单号", "收货地址", "详细地址", "运输方式", "使用返款", "需求交货日期"];
  }
  if (form.supplier === "追觅") return ["详细地址", "备注"];
  if (form.supplier === "翰林汇") {
    return ["返利使用比例", "SEC业务", "发货仓库", "SEC地址编码", "支付方式", "等款订单", "厂商PO", "公司", "省份"];
  }
  return [];
});
watch(
  [() => form.type, () => form.supplier],
  () => {
    if (!isRobotOrderSupplier.value) form.dynamic.robotOrder = false;
  },
);
const canonicalBudgetGoodsType = computed(
  () =>
    ({
      FA囤货: "FA-囤货分销",
      项目A: "项目A类",
      A类: "项目A类",
      项目B: "项目B类",
      B类: "项目B类",
      "FA-以销定采": "FA以销定采",
    })[form.type] || form.type,
);
const budgetGoodsUsesExternal = computed(() =>
  ["订单导向分销", "FA以销定采", "项目A类", "项目B类"].includes(
    canonicalBudgetGoodsType.value,
  ),
);
const budgetGoodsShowCurrentStock = computed(() => true);
const budgetGoodsShowSaleCycle = computed(() =>
  ["产品导向分销", "FA-囤货分销"].includes(canonicalBudgetGoodsType.value),
);
const budgetGoodsRequireBusinessUnit = computed(
  () => canonicalBudgetGoodsType.value !== "产品导向分销",
);
const budgetGoodsRequirePriceDate = computed(() =>
  canonicalBudgetGoodsType.value === "项目B类",
);
const budgetGoodsRequireReward = computed(
  () => canonicalBudgetGoodsType.value === "项目B类",
);
const budgetGoodsShowRewardDate = computed(
  () => true,
);
const budgetGoodsRequireRewardDate = computed(() =>
  ["FA-囤货分销", "项目B类"].includes(canonicalBudgetGoodsType.value),
);
const budgetGoodsPriceDateLabel = computed(() =>
  ["FA以销定采", "项目A类"].includes(canonicalBudgetGoodsType.value)
    ? "预计价保到账日期"
    : "预提价保到账日期",
);
const businessUnitField = computed(
  () =>
    currentTypeConfig.value.fields.find(
      (field) => field.key === "businessUnit",
    ) || {
      key: "businessUnit",
      label: "业务单元",
      kind: "select",
      options: ["西南业务部", "华东业务部"],
      required: true,
    },
);
const basicTypeFields = computed(() =>
  currentTypeConfig.value.fields.filter(
    (field) =>
      !["businessUnit", "marketEnvironment", "profitBackfill"].includes(
        field.key,
      ),
  ),
);
const contractBudgetTypeConfig = computed(
  () =>
    businessTypeConfigs[contractDraft.budget?.type] ||
    businessTypeConfigs.产品导向分销,
);
const contractBudgetBasicFields = computed(() =>
  contractBudgetTypeConfig.value.fields.filter(
    (field) => !["businessUnit", "marketEnvironment"].includes(field.key),
  ),
);
const documentData = reactive({
  code: "",
  owner: "张晨",
  supplier: "成都星海科技有限公司",
  type: "产品导向分销",
});
const goods = ref([
  {
    lowFlow: true,
    spuName: "ThinkPad X1 笔记本",
    skuCode: "TP-X1C-U7-32-1T",
    skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB / 黑色",
    specModel: "Ultra 7 / 32G / 1TB SSD",
    businessUnit: "西南业务部",
    budgetQuantity: 30,
    availableQuantity: 24,
    purchaseQuantity: 20,
    lastPurchasePrice: 10800,
    firstInboundDate: "2026-09-15",
    turnoverMonths: 2,
    goodsStatus: "低流速",
    warehouseName: "成都中心仓",
    inboundQuantity: 20,
    huaweiCode: "HW-TP-X1-001",
    huaweiEnabled: true,
    discountPrice: 13000,
    purchaseAmount: 10900,
    limitPrice: 12800,
    salePrice: 13200,
    stock: 35,
    numberStockUsed: 0,
    inPriceStockUsed: 10600,
    saleCycle: 45,
    safeAmount: 100,
    arriveDate: "2026-09-30",
    priceProtectionDate: "2026-09-30",
    rewardAmount: 80,
    rewardDate: "2026-10-15",
  },
  {
    spuName: "ThinkBook 16+ 笔记本",
    skuCode: "TB16-U5-32-1T",
    skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB / 灰色",
    specModel: "Ultra 5 / 32G / 1TB SSD",
    businessUnit: "西南业务部",
    budgetQuantity: 18,
    availableQuantity: 12,
    purchaseQuantity: 10,
    lastPurchasePrice: 8000,
    firstInboundDate: "2026-09-18",
    turnoverMonths: 1,
    goodsStatus: "正常",
    warehouseName: "华东中转仓",
    inboundQuantity: 8,
    huaweiCode: "HW-TB16-002",
    huaweiEnabled: false,
    discountPrice: 9100,
    purchaseAmount: 8100,
    limitPrice: 9000,
    salePrice: 9200,
    stock: 18,
    numberStockUsed: 0,
    inPriceStockUsed: 7900,
    saleCycle: 30,
    safeAmount: 80,
    arriveDate: "2026-09-30",
    priceProtectionDate: "2026-09-30",
    rewardAmount: 50,
    rewardDate: "2026-10-15",
  },
]);
const budgetAttachmentExamples = [
  { name: "渠道报价与销售预测.xlsx", size: "1.8 MB" },
  { name: "供应商产品报价单.pdf", size: "2.4 MB" },
  { name: "低流速商品库存情况及分阶段销售计划补充说明（华东区域九月预算）.xlsx", size: "960 KB" },
  { name: "项目预算价格依据及商务沟通确认截图.png", size: "3.2 MB" },
];
const slowSkuCount = computed(() => new Set(goods.value.filter(row => row.lowFlow === true && row.skuCode).map(row => row.skuCode)).size);
function isLowFlowGoods(row) {
  if (!row) return false;
  if (row.lowFlow === true) return true;
  return goods.value.some(
    (item) =>
      item.lowFlow === true &&
      ((row.skuCode && item.skuCode === row.skuCode) ||
        (row.spuName && item.spuName === row.spuName)),
  );
}
const budgetGoodsDefaultVisibleCount = 5;
const budgetGoodsExpanded = ref(false);
const visibleBudgetGoods = computed(() =>
  budgetGoodsExpanded.value ? goods.value : goods.value.slice(0, budgetGoodsDefaultVisibleCount),
);
const goodsTotalQuantity = computed(() => goods.value.reduce((sum, row) => sum + Number(row.purchaseQuantity || 0), 0));
const budgetGoodsPurchaseTotal = computed(() => goods.value.reduce((sum, row) => sum + Number(row.purchaseQuantity || 0) * Number(row.purchaseAmount || 0), 0));
const budgetGoodsSalesTotal = computed(() => goods.value.reduce((sum, row) => sum + Number(row.purchaseQuantity || 0) * Number(row.salePrice || 0), 0));
function goodsTotalAmount(type) {
  return goods.value.reduce((sum, row) => sum + Number(row.purchaseQuantity || 0) * Number(type === "purchase" ? row.purchaseAmount : row.salePrice || 0), 0);
}
const contractGoodsAlerts = computed(() => {
  const alerts = [];
  if (slowSkuCount.value > 0) alerts.push(`低流速商品 ${slowSkuCount.value} 种`);
  return alerts;
});
const budgetReminders = computed(() => {
  const items = [];
  const customer = form.dynamic?.customer;
  const riskEntity = customer || form.supplier;
  if (riskEntity) {
    items.push({
      text: `${customer ? "客户" : "供应商"}存在风险`,
      riskValue: "黑名单",
      level: "risk",
      target: "basic",
    });
  }
  if (isEditing.value) {
    if (!form.supplier) items.push({ text: "请选择供应商", target: "basic" });
    if (!goods.value.length) items.push({ text: "请添加商品明细", target: "goods" });
  }
  if (slowSkuCount.value) {
    items.push({
      text: mode.value === "audit" ? "低流速商品，请复核采购数量及销售计划" : "低流速商品",
      riskValue: `${slowSkuCount.value}种`,
      level: "reminder",
      tagValue: true,
      target: "goods",
    });
  }
  return items;
});
const budgetMarginRateWarningLine = 15;
const budgetValidationTriggered = ref(false);
const budgetMaxSaleCycle = computed(() =>
  isEditing.value ? Math.max(0, ...goods.value.map(row => Number(row.saleCycle) || 0))
    : (form.saleDays ?? Math.max(0, ...goods.value.map(row => Number(row.saleCycle) || 0))),
);
const budgetProfitDescriptionRequired = computed(() => {
  const rate = Number.parseFloat(metrics.value.find(item => item.label === "预期毛利率")?.value);
  return Number.isFinite(rate) && (rate < 0 || rate > 100);
});
const budgetProfitDescriptionError = computed(() =>
  budgetValidationTriggered.value && budgetProfitDescriptionRequired.value && !form.profitDesc?.trim()
    ? "当前毛利率小于0或大于100%，请填写利润说明" : "",
);
function isBudgetMarginRateAbnormal(value) {
  const rate = typeof value === "number" ? value : Number.parseFloat(String(value ?? "").replace("%", ""));
  return Number.isFinite(rate) && rate < budgetMarginRateWarningLine;
}
const budgetSummaryMetrics = computed(() => metrics.value.filter(item => ["预计销售收入", "预计毛利", "预期毛利率"].includes(item.label)));
const metrics = computed(() => {
  const cost = goods.value.reduce(
      (s, x) => s + x.purchaseQuantity * x.purchaseAmount,
      0,
    ),
    revenue = goods.value.reduce(
      (s, x) => s + (Number(x.purchaseQuantity || 0) + Number(x.numberStockUsed || 0)) * Number(x.salePrice || 0),
      0,
    ),
    stockCost = goods.value.reduce(
      (s, x) => s + Number(x.numberStockUsed || 0) * Number(x.inPriceStockUsed || 0),
      0,
    ),
    supplierIncome = goods.value.reduce(
      (sum, row) => sum + Number(row.purchaseQuantity || 0) *
        (Number(row.safeAmount || 0) + Number(row.rewardAmount || 0)),
      0,
    ),
    profitBackfill = Number(form.dynamic.profitBackfill || 0),
    profit = revenue - cost - stockCost + supplierIncome + profitBackfill,
    marginRate = revenue > 0 ? (profit / revenue) * 100 : null;
  const capitalDays = isSalesBudgetType.value
    ? Number(form.salesDays || 0) - Number(form.purchaseDays || 0)
    : Math.max(...goods.value.map(item => Number(item.saleCycle || 0)), 0) - Number(form.purchaseDays || 0);
  const monthAvgRate = marginRate !== null && marginRate > 0 && capitalDays > 0
    ? marginRate / (capitalDays / 30)
    : null;
  return [
    {
      label: "预计销售收入",
      value: `¥${revenue.toLocaleString()}`,
      note: "",
      rule: "计算方式：各商品【单台销售价 ×（采购数量＋使用库存商品数量）】相加。未使用库存商品时，库存数量按0计算。",
    },
    {
      label: "预计采购成本",
      value: `¥${cost.toLocaleString()}`,
      note: "",
      rule: "计算方式：各商品【单台采购价 × 采购数量】相加。使用库存商品成本单独计算，不计入本字段。",
    },
    ...(isSalesBudgetType.value
      ? [
          {
            label: "使用库存商品成本",
            value: `¥${stockCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`,
            note: "",
            rule: "计算方式：各商品【使用库存商品数量 × 库存商品单台成本价】相加。库存商品单台成本价由系统按SKU查询当前在库成本价。",
          },
        ]
      : []),
    {
      label: "预提价保、奖励总额",
      value: `¥${supplierIncome.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`,
      note: "",
      rule: "计算方式：各商品【（预提单台价保＋预提单台奖励）× 采购数量】相加。",
    },
    {
      label: "预计毛利",
      value: `¥${profit.toLocaleString()}`,
      note: "",
      rule: "计算方式：预计销售收入－预计采购成本－使用库存商品成本＋预提价保、奖励总额＋项目单毛利回补总额。",
    },
    {
      label: "预期毛利率",
      value: marginRate !== null ? `${marginRate.toFixed(2)}%` : "—",
      note: isBudgetMarginRateAbnormal(marginRate) ? `低于${budgetMarginRateWarningLine}%预警线` : "",
      warning: isBudgetMarginRateAbnormal(marginRate),
      rule: `计算方式：预计毛利 ÷ 预计销售收入 × 100%，结果保留2位小数；低于${budgetMarginRateWarningLine}%时提示。`,
    },
    {
      label: "预计月均毛利率",
      value: monthAvgRate !== null ? `${monthAvgRate.toFixed(2)}%` : "—",
      note: "",
      warning: false,
      rule: "计算方式：预期毛利率 ÷〔（资金占用天数）÷30〕。产品导向及囤货场景的资金占用天数＝最长销售周期－采购账期；以销定采及项目场景＝销售账期－采购账期。周期差≤0或预期毛利率≤0时显示“—”，结果保留2位小数。",
    },
  ];
});
const pendingItems = computed(() =>
  budgets.value.filter((x) => x.status === "审批中"),
);
const approvalItems = ref([
  {
    state: "pending",
    statusLabel: "待审批",
    businessType: "合同变更",
    title: "采购合同变更审批",
    code: "HTBG-202609-00001",
    supplier: "四川智联商贸有限公司",
    applicant: "张晨",
    owner: "张晨",
    department: "采购部",
    currentNode: "合同负责人审批",
    submittedAt: "2026-09-11 10:30",
    type: "FA囤货",
    contractType: "purchase",
    sourceContractCode: "CGHT-202608-00192",
  },
  {
    state: "pending",
    statusLabel: "待审批",
    businessType: "分销产品预算",
    title: "预算审批",
    code: "YSGL-202608-02660",
    supplier: "成都星海科技有限公司",
    applicant: "张晨",
    owner: "张晨",
    department: "销售部",
    currentNode: "财务负责人审批",
    submittedAt: "2026-08-21 10:24",
    type: "产品导向分销",
  },
  {
    state: "pending",
    statusLabel: "待审批",
    businessType: "销售订单",
    title: "销售订单审批",
    code: "XSDD-202608-02816",
    supplier: "四川智联商贸有限公司",
    applicant: "周敏",
    owner: "周敏",
    department: "销售部",
    currentNode: "部门负责人审批",
    submittedAt: "2026-08-20 16:08",
    type: "产品导向分销",
  },
  {
    state: "pending",
    statusLabel: "待审批",
    businessType: "采购合同",
    title: "采购合同审批",
    code: "CGHT-202608-00192",
    supplier: "成都云帆数码有限公司",
    applicant: "李然",
    owner: "李然",
    department: "采购部",
    currentNode: "法务审批",
    submittedAt: "2026-08-19 14:35",
    type: "FA囤货",
  },
  {
    state: "done",
    statusLabel: "已通过",
    businessType: "分销产品预算",
    title: "预算审批",
    code: "YSGL-202608-02658",
    supplier: "四川智联商贸有限公司",
    applicant: "周敏",
    owner: "周敏",
    department: "销售部",
    currentNode: "审批完成",
    submittedAt: "2026-08-18 09:42",
    type: "FA囤货",
  },
  {
    state: "done",
    statusLabel: "已驳回",
    businessType: "采购订单",
    title: "采购订单审批",
    code: "CGDD-202608-00103",
    supplier: "成都启明科技有限公司",
    applicant: "陈浩",
    owner: "陈浩",
    department: "采购部",
    currentNode: "已退回申请人",
    submittedAt: "2026-08-17 11:20",
    type: "产品导向分销",
  },
  {
    state: "pending",
    statusLabel: "待审批",
    businessType: "销售合同",
    title: "销售合同审批",
    code: "XSHT-202608-00021",
    supplier: "成都启航科技有限公司",
    applicant: "当前用户",
    owner: "当前用户",
    department: "销售部",
    currentNode: "财务负责人审批",
    submittedAt: "2026-08-21 09:10",
    type: "产品导向分销",
  },
]);
const approvalCounts = computed(() => ({
  pending: approvalItems.value.filter((x) => x.state === "pending").length,
  done: approvalItems.value.filter((x) => x.state === "done").length,
  mine: approvalItems.value.filter((x) => x.state === "mine").length,
}));
const filteredApprovalItems = computed(() =>
  approvalItems.value.filter((item) => {
    const range = approvalFilters.dateRange || [];
    const date = item.submittedAt.slice(0, 10);
    return (
      item.state === approvalTab.value &&
      (!approvalFilters.businessType ||
        item.businessType === approvalFilters.businessType) &&
      (!approvalFilters.department ||
        item.department === approvalFilters.department) &&
      (!approvalFilters.keyword ||
        [item.code, item.applicant, item.supplier].some((x) =>
          x.includes(approvalFilters.keyword),
        )) &&
      (!range.length || (date >= range[0] && date <= range[1]))
    );
  }),
);
const filteredBudgets = computed(() =>
  budgets.value.filter((x) => {
    const range = advancedFilters.dateRange || [],
      date = (x.created || "").slice(0, 10);
    return (
      (listStatus.value === "全部" || x.status === listStatus.value) &&
      Object.values(x).some((v) => String(v).includes(keyword.value)) &&
      (!advancedFilters.code || x.code.includes(advancedFilters.code)) &&
      (!advancedFilters.owner || x.owner.includes(advancedFilters.owner)) &&
      (!advancedFilters.supplier ||
        x.supplier.includes(advancedFilters.supplier)) &&
      (!advancedFilters.type || x.type === advancedFilters.type) &&
      (!advancedFilters.status || x.status === advancedFilters.status) &&
      (!range.length || (date >= range[0] && date <= range[1]))
    );
  }),
);
const filteredContractRows = computed(() => {
  return contractRows.value.filter((row) => row.contractMode !== "framework").filter(
    (row) =>
      (!contractTypeFilter.value || row.type === contractTypeFilter.value) &&
      (!contractDocumentTypeFilter.value ||
        (row.documentType || "original") === contractDocumentTypeFilter.value) &&
      (!contractStatusFilter.value ||
        row.status === contractStatusFilter.value) &&
      (!contractKeyword.value ||
        [
          row.code,
          row.enterprise,
          row.owner,
          row.budgetCode,
          row.orderCode,
        ].some((value) => String(value).includes(contractKeyword.value))),
  );
});
const contractModules = computed(() => [
  {
    id: "contract-basic-section",
    order: "01",
    label: "基础信息",
    note: "已完成",
  },
  {
    id: "contract-related-section",
    order: "02",
    label: "关联单据",
    note: "已完成",
  },
  {
    id: "contract-list-section",
    order: "03",
    label: contractDraft.type === "purchase" ? "采购清单" : "销售清单",
    note: contractDraft.type === "purchase" ? "1项风险" : "已完成",
  },
  {
    id: "contract-content-section",
    order: "04",
    label: "合同信息",
    note: "已填写",
  },
  ...(contractDraft.type === "purchase" ||
  (contractDraft.type === "sale" && contractDraft.contractMode !== "framework")
    ? [
        {
          id: "contract-task-section",
          order: "05",
          label: "后续任务",
          note:
            contractDraft.type === "purchase"
              ? `${purchaseOrderTasks.value.length}条`
              : contractDraft.autoCreateSaleOrder
                ? "已开启"
                : "未开启",
        },
      ]
    : []),
]);
const contractTotals = computed(() => {
  const total = goods.value.reduce((sum, row) => sum + Number(row.purchaseQuantity || 0) * Number(contractDraft.type === "purchase" ? row.purchaseAmount : row.salePrice || 0), 0);
  const rate = Number.parseFloat(contractDraft.taxRate) || 0;
  const net = Math.round(total / (1 + rate / 100) * 100) / 100;
  return { total, net, tax: Math.round((total - net) * 100) / 100,
    quantity: goods.value.reduce((sum, row) => sum + Number(row.purchaseQuantity || 0), 0) };
});
const formatContractMoney = value => `¥${Number(value).toLocaleString("zh-CN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
const formatContractChangeDifference = value => {
  const amount = Number(value) || 0;
  if (amount > 0) return `+${formatContractMoney(amount)}`;
  if (amount < 0) return `-${formatContractMoney(Math.abs(amount))}`;
  return formatContractMoney(0);
};
const canEditBudgetGoodsStructure = computed(() =>
  mode.value !== "edit" || ![1, 2].includes(documentData.editType),
);
function budgetFieldLocked(key) {
  if (mode.value !== "edit") return false;
  const editType = documentData.editType ?? 3;
  const fieldKey = ({ capitalOccupied: "isAdvancePayment", projectRebate: "isBelongToAfterProjectOrder" })[key] || key;
  if (editType === 2) return fieldKey !== "businessTag";
  if (editType === 1) return !["salePurchaseEnterpriseId", "billTime", "profitDesc", "other", "businessTag"].includes(fieldKey);
  return false;
}
function budgetGoodsFieldLocked(row, key) {
  if (mode.value !== "edit") return false;
  const sourceKey = ({ priceProtectionDate: "arriveDate", rewardDate: "rewardArriveDate" })[key] || key;
  if (row.purchaseStatusValue === 1 || row.purchaseContractStatusValue === 1 || documentData.editType === 2) return true;
  const allowed = row.canChangeSkuDictList ??
    ((row.saleStatusValue === 1 || row.saleContractStatusValue === 1 || documentData.editType === 1)
      ? ["purchaseQuantity", "purchaseAmount", "numberStockUsed", "inPriceStockUsed", "safeAmount", "arriveDate", "rewardAmount", "rewardArriveDate"] : null);
  return Array.isArray(allowed) && !allowed.includes(sourceKey);
}
const budgetEditOriginalGoods = [
  {
    originalPurchaseQuantity: 28,
    originalPurchaseAmount: 10900,
    originalStockUsed: 0,
    originalSalePrice: 13200,
  },
  {
    originalPurchaseQuantity: 12,
    originalPurchaseAmount: 8200,
    originalStockUsed: 2,
    originalSalePrice: 9400,
  },
];
const budgetChangedGoodsPreview = computed(() =>
  goods.value.map((row, index) => {
    const original = budgetEditOriginalGoods[index] || {
      originalPurchaseQuantity: row.purchaseQuantity,
      originalPurchaseAmount: row.purchaseAmount,
      originalStockUsed: row.numberStockUsed,
      originalSalePrice: row.salePrice,
    };
    return {
      spuName: row.spuName,
      skuCode: row.skuCode,
      skuName: row.skuName,
      rows: [
        {
          changeType: "原",
          spuName: row.spuName,
          skuName: row.skuName,
          purchaseQuantity: original.originalPurchaseQuantity,
          purchasePrice: formatContractMoney(original.originalPurchaseAmount),
          stockQuantity: original.originalStockUsed,
          salePrice: formatContractMoney(original.originalSalePrice),
        },
        {
          changeType: "新",
          spuName: row.spuName,
          skuName: row.skuName,
          purchaseQuantity: row.purchaseQuantity,
          purchasePrice: formatContractMoney(row.purchaseAmount),
          stockQuantity: row.numberStockUsed,
          salePrice: formatContractMoney(row.salePrice),
        },
      ],
    };
  }),
);
const contractChangeOriginalAmount = computed(() => {
  const raw = activeContractChangePage.value?.data?.changeBeforeAmount ||
    activeContractChangePage.value?.data?.amount ||
    "¥380,000.00";
  return Number(String(raw).replace(/[¥,]/g, "")) || 380000;
});
const contractChangeOriginalInfo = computed(() =>
  activeContractChangePage.value?.data?.originalContractSnapshot || {},
);
const contractChangeOriginalNetAmount = computed(() =>
  contractChangeOriginalAmount.value / (1 + (Number.parseFloat(contractChangeOriginalInfo.value.taxRate) || 0) / 100),
);
const contractChangeOriginalSignedAmount = computed(() => {
  const raw = activeContractChangePage.value?.data?.originalSignedAmount ||
    activeContractChangePage.value?.data?.changeBeforeAmount ||
    activeContractChangePage.value?.data?.amount ||
    "¥380,000.00";
  return Number(String(raw).replace(/[¥,]/g, "")) || 380000;
});
const contractChangeAmount = computed(() =>
  contractChangeGoods.value.reduce(
    (sum, row) => sum + Number(row.quantity || 0) * Number(row.price || 0),
    0,
  ),
);
const contractChangeTotalQuantity = computed(() =>
  contractChangeGoods.value.reduce((sum, row) => sum + Number(row.quantity || 0), 0),
);
const contractChangeGoodsCompareRows = computed(() =>
  contractChangeGoods.value.flatMap((product, productIndex) => {
    const originalQuantity = product.isNew ? null : Number(product.originalQuantity || 0);
    const originalPrice = product.isNew ? null : Number(product.originalPrice || 0);
    const currentQuantity = Number(product.quantity || 0);
    const currentPrice = Number(product.price || 0);
    const changedFields = [
      ...(product.isNew || originalQuantity !== currentQuantity ? ["quantity"] : []),
      ...(product.isNew || originalPrice !== currentPrice ? ["price"] : []),
      ...(product.isNew || originalQuantity * originalPrice !== currentQuantity * currentPrice ? ["total"] : []),
    ];
    const common = {
      product,
      productIndex,
      productChangeType: product.changeType,
      spuName: product.spuName,
      skuCode: product.skuCode,
      skuName: product.skuName,
      specModel: product.specModel,
      changedFields,
      mergeSpan: 2,
    };
    return [
      {
        ...common,
        valueType: "原",
        quantity: originalQuantity,
        price: originalPrice,
        total: originalQuantity == null || originalPrice == null ? null : originalQuantity * originalPrice,
        mergeFirst: true,
      },
      {
        ...common,
        valueType: "新",
        quantity: currentQuantity,
        price: currentPrice,
        total: currentQuantity * currentPrice,
        mergeFirst: false,
      },
    ];
  }),
);
function contractChangeGoodsCompareSpanMethod({ row, column }) {
  const shouldMerge = column.property === "productChangeType" || column.label === "操作";
  if (!shouldMerge) return [1, 1];
  return row.mergeFirst ? [row.mergeSpan, 1] : [0, 0];
}
function contractChangeGoodsCompareCellClassName({ row, column }) {
  return row.changedFields?.includes(column.property) ? "contract-history-changed-cell" : "";
}
const contractChangeAfterAmount = computed(() => {
  const raw = activeContractChangePage.value?.data?.changeAfterAmount;
  return raw
    ? Number(String(raw).replace(/[¥,]/g, "")) || contractChangeAmount.value
    : contractChangeAmount.value;
});
const contractChangeAmountDifference = computed(() => {
  const raw = activeContractChangePage.value?.data?.changeAdjustmentAmount;
  return raw
    ? Number(String(raw).replace(/[¥,]/g, "")) || 0
    : contractChangeAfterAmount.value - contractChangeOriginalAmount.value;
});
const contractChangeNetAmount = computed(() => {
  const rate = Number.parseFloat(contractChangeTerms.taxRate) || 0;
  return contractChangeAmount.value / (1 + rate / 100);
});
const contractChangeFieldDifferenceRows = computed(() => {
  const originalRate = Number.parseFloat(contractChangeOriginalInfo.value.taxRate) || 0;
  const currentRate = Number.parseFloat(contractChangeTerms.taxRate) || 0;
  const originalAmount = contractChangeOriginalAmount.value;
  const currentAmount = ["create", "edit"].includes(activeContractChangePage.value?.contractChangePageMode)
    ? contractChangeAmount.value
    : contractChangeAfterAmount.value;
  const originalNetAmount = originalAmount / (1 + originalRate / 100);
  const currentNetAmount = currentAmount / (1 + currentRate / 100);
  const originalFileMode = contractChangeOriginalInfo.value.contractMode === "generated" ? "系统生成合同" : "上传合同";
  const currentFileMode = contractChangeFileMode.value === "generated" ? "系统生成合同" : contractChangeFileMode.value === "framework" ? "适用框架协议" : "上传合同";
  const moneyRow = (field, originalValue, afterValue) => ({
    field,
    originalValue: formatContractMoney(originalValue),
    afterValue: formatContractMoney(afterValue),
    changeNote: formatContractChangeDifference(afterValue - originalValue),
    changed: Math.abs(afterValue - originalValue) > 0.005,
  });
  const textRow = (field, originalValue, afterValue) => ({
    field,
    originalValue,
    afterValue,
    changeNote: "已修改",
    changed: String(originalValue) !== String(afterValue),
  });
  return [
    textRow("合同情况", originalFileMode, currentFileMode),
    moneyRow("合同总金额（含税）", originalAmount, currentAmount),
    moneyRow("合同总金额（不含税）", originalNetAmount, currentNetAmount),
    moneyRow("合同税额", originalAmount - originalNetAmount, currentAmount - currentNetAmount),
  ].filter(row => row.changed);
});
function contractChangeFieldDifferenceCellClassName({ row, column }) {
  if (!row.changed) return "";
  if (column.property === "changeNote") return "contract-change-field-diff-change";
  return "";
}
const contractChangeEditable = computed(() =>
  ["create", "edit"].includes(activeContractChangePage.value?.contractChangePageMode),
);
const contractChangeReadonly = computed(() =>
  ["detail", "audit"].includes(activeContractChangePage.value?.contractChangePageMode),
);
const contractChangeSalesSource = computed(() => {
  const contract = activeContractChangePage.value?.data;
  if (contract?.type !== "sale") return "";
  if (contract.goodsSource) return contract.goodsSource;
  return contract.orderCode && contract.orderCode !== "-" ? "salesOrder" : "budget";
});
const contractChangeAffectedOrderRows = computed(() => {
  const isPurchase = activeContractChangePage.value?.data?.type === "purchase";
  return [{
    type: isPurchase ? "采购订单" : "销售订单",
    code: activeContractChangePage.value?.data?.orderCode || (isPurchase ? "CGDD-202608-00103" : "XSDD-202608-00286"),
    status: isPurchase ? "入库中" : "出库中",
    amount: formatContractMoney(isPurchase ? 299000 : 356000),
  }];
});
const contractChangeAffectedStockRows = computed(() => {
  const isPurchase = activeContractChangePage.value?.data?.type === "purchase";
  return [{
    type: isPurchase ? "采购入库单" : "销售出库单",
    code: isPurchase ? "RKD-202609-00128" : "CKD-202609-00216",
    status: isPurchase ? "部分入库" : "部分出库",
    executed: "20 / 30",
  }];
});
const contractChangeAffectedSettlementRows = computed(() => {
  const isPurchase = activeContractChangePage.value?.data?.type === "purchase";
  return [{
    type: isPurchase ? "付款单" : "收款单",
    code: isPurchase ? "FKD-202609-00086" : "SKD-202609-00109",
    status: isPurchase ? "部分付款" : "部分收款",
    amount: formatContractMoney(100000),
  }];
});
const contractChangeDocumentCode = computed(() =>
  activeContractChangePage.value?.data?.changeCode ||
  (activeContractChangePage.value?.data?.documentType === "change"
    ? activeContractChangePage.value.data.code
    : "HTBG-202609-00001"),
);
const contractChangeSealStatus = computed(() => {
  const row = activeContractChangePage.value?.data;
  return row?.currentContractChange?.sealStatus || row?.changeSealStatus || "";
});
const contractChangeStatus = computed(() => {
  const mode = activeContractChangePage.value?.contractChangePageMode;
  if (["create", "edit"].includes(mode)) return "编辑中";
  if (mode === "audit") return "审批中";
  return activeContractChangePage.value?.data?.changeStatus ||
    (activeContractChangePage.value?.data?.documentType === "change"
      ? activeContractChangePage.value.data.status
      : "已生效");
});
const contractChangeModules = computed(() => [
  { id: "contract-change-reason", order: "01", label: "修改原因" },
  { id: "contract-change-budget", order: "02", label: "预算变更记录" },
  { id: "contract-change-original", order: "03", label: "原合同基础信息" },
  { id: "contract-change-content", order: "04", label: "合同变化" },
  ...(contractChangeReadonly.value
      ? [
          { id: "contract-change-impact", order: "05", label: "影响单据" },
          { id: "contract-change-approval", order: "06", label: "审批进度" },
          { id: "contract-change-comments", order: "07", label: "审批评论" },
        ]
    : []),
]);
const currentContractModuleLabel = computed(
  () =>
    contractModules.value.find(
      (item) => item.id === currentContractModule.value,
    )?.label || "基础信息",
);
const filteredProductOptions = computed(() =>
  productOptions.value.filter(
    (item) =>
      (!productFilters.keyword ||
        [item.spuName, item.skuCode, item.skuName].some((value) =>
          value.toLowerCase().includes(productFilters.keyword.toLowerCase()),
        )) &&
      (!productFilters.businessUnit ||
        item.businessUnit === productFilters.businessUnit) &&
      (!productFilters.inStockOnly || item.stock > 0),
  ),
);
const selectableProductSelection = computed(() =>
  productSelection.value.filter((item) => !isProductAdded(item)),
);
const currentDocument = computed(
  () => !!tabs.value.find((x) => x.key === activeTab.value)?.mode,
);
const activeContractPage = computed(() => {
  const tab = tabs.value.find((x) => x.key === activeTab.value);
  return tab?.contractPageMode === "detail" ? tab : null;
});
const contractPageDisplayTitle = computed(() => {
  const contract = activeContractPage.value?.data;
  if (!contract) return "合同详情";
  const typeLabel = contract.typeLabel || (contract.type === "purchase" ? "采购合同" : "销售合同");
  return `${typeLabel}${contract.status === "审批中" ? "审批" : "详情"}`;
});
const activeContractSourceOrder = computed(() => {
  const contract = activeContractPage.value?.data;
  if (!contract || contract.goodsSource !== "salesOrder") return null;
  const sourceOrder = saleOrderRows.value.find((row) => row.code === contract.orderCode) || {};
  return {
    businessType: sourceOrder.businessType || businessTypeDisplay(contract.budget?.type),
    creationMethod: sourceOrder.creationMethod || "合同和订单一起审核",
    budgetCode: sourceOrder.budgetCode || contract.budgetCode || "—",
    contractCode: contract.code || sourceOrder.contractCode || "—",
    customer: sourceOrder.customer || contract.enterprise || "—",
    salesman: sourceOrder.salesman || contract.owner || "—",
    prepaymentAllocated: sourceOrder.prepaymentAllocated || "¥0.00",
    department: sourceOrder.department || "销售部",
    entity: sourceOrder.entity || "四川科瑞供应链管理有限公司",
    invoiceType: sourceOrder.invoiceType || "—",
    billTime: sourceOrder.billTime ?? contract.billTime ?? "—",
    amount: sourceOrder.amount || contract.amount || "—",
    rebateAmount: sourceOrder.rebateAmount || "¥0.00",
    discountAmount: sourceOrder.discountAmount || "¥0.00",
    freightRemark: sourceOrder.freightRemark || "—",
    substituteDelivery: sourceOrder.substituteDelivery || "否",
    contact: sourceOrder.contact || contract.shippingAddressList?.[0]?.contact || "—",
    phone: sourceOrder.phone || contract.shippingAddressList?.[0]?.phone || "—",
    address:
      sourceOrder.address ||
      [contract.shippingAddressList?.[0]?.provinceCityDistrict, contract.shippingAddressList?.[0]?.receiveAddress]
        .filter(Boolean)
        .join(" ") ||
      "—",
    creator: sourceOrder.creator || contract.owner || "—",
    created: sourceOrder.created || contract.created || "—",
    status: sourceOrder.status || "—",
    documentSource: sourceOrder.documentSource || "线下",
    code: sourceOrder.code || contract.orderCode || "—",
    autoSettlement: sourceOrder.autoSettlement || "—",
    autoPaymentNotice: sourceOrder.autoPaymentNotice || "—",
    businessUnit: sourceOrder.businessUnit || "—",
    priceProtection: sourceOrder.priceProtection || "¥0.00",
    province: sourceOrder.province || sourceOrder.provinceCityDistrict || contract.shippingAddressList?.[0]?.provinceCityDistrict || "—",
    tags: sourceOrder.tags || [],
    remark: sourceOrder.remark || "—",
    attachment: sourceOrder.attachment || "—",
  };
});
const activeContractChangeRecords = computed(() =>
  contractChangeRecords.value.filter(
    (record) => record.sourceContractCode === activeContractPage.value?.data?.code,
  ),
);
const contractDetailGoods = computed(() => {
  if (!activeContractPage.value?.data?.hasChange || activeContractPage.value?.data?.type !== "sale") {
    return goods.value;
  }
  return goods.value.map((row, index) => ({
    ...row,
    purchaseQuantity: index === 0 ? 20 : 10,
    salePrice: index === 0 ? 12600 : 9160,
  }));
});
const contractGoodsDefaultVisibleCount = 5;
const contractGoodsExpanded = ref(false);
const visibleContractDetailGoods = computed(() =>
  contractGoodsExpanded.value
    ? contractDetailGoods.value
    : contractDetailGoods.value.slice(0, contractGoodsDefaultVisibleCount),
);
const contractDetailGoodsTotalQuantity = computed(() =>
  contractDetailGoods.value.reduce(
    (sum, row) => sum + Number(row.purchaseQuantity || 0),
    0,
  ),
);
const contractDetailGoodsTotalAmount = computed(() =>
  contractDetailGoods.value.reduce(
    (sum, row) =>
      sum +
      Number(row.purchaseQuantity || 0) *
        Number(activeContractPage.value?.data?.type === "purchase" ? row.purchaseAmount : row.salePrice || 0),
    0,
  ),
);
const contractDetailAmountNumber = computed(() =>
  Number(String(activeContractPage.value?.data?.amount || 0).replace(/[¥,]/g, "")) || 0,
);
const contractDetailNetAmount = computed(() => contractDetailAmountNumber.value / 1.13);
const contractDetailTaxAmount = computed(
  () => contractDetailAmountNumber.value - contractDetailNetAmount.value,
);
const activeContractChangePage = computed(() => {
  const tab = tabs.value.find((x) => x.key === activeTab.value);
  return tab?.contractChangePageMode ? tab : null;
});
const contractChangePageDisplayTitle = computed(() => {
  const page = activeContractChangePage.value;
  if (!page) return "合同变更";
  const contract = page.data;
  const typeLabel = contract.typeLabel || (contract.type === "purchase" ? "采购合同" : "销售合同");
  if (page.contractChangePageMode === "audit") return `${typeLabel}变更审批`;
  if (page.contractChangePageMode === "detail") return `${typeLabel}变更详情`;
  return `${typeLabel}变更`;
});
const activeOrderPage = computed(() => {
  const tab = tabs.value.find((x) => x.key === activeTab.value);
  return tab?.orderPageMode ? tab : null;
});
const orderPageReadonly = computed(() =>
  ["detail", "audit"].includes(activeOrderPage.value?.orderPageMode),
);
// 演示登录人为张晨；修改能力须同时满足入口、制单人及原单据状态。
const orderDetailEditing = ref(false);
watch(activeTab, () => { orderDetailEditing.value = false; });
let orderDetailModificationSnapshot = null;
const orderDetailCanModify = computed(() => {
  const page = activeOrderPage.value;
  if (page?.orderPageMode !== "detail" || orderDraft.creator !== "张晨") return false;
  if (page.data.source === 1 || page.data.isBeforeSwitching) return false;
  const status = page.data.statusValue ?? ({
    待出库: 2, 待发货: 2, 待入库: 2, 出库中: 3, 入库中: 3,
    完成: 4, 已完成: 4, 关单: 9,
  }[page.data.status]);
  return [2, 3, 4, 9].includes(status);
});
const canEditOrderStatement = computed(() => orderDetailCanModify.value && orderDetailEditing.value);
const canEditSupplierOrderCodes = computed(() =>
  !orderPageReadonly.value ||
  (canEditOrderStatement.value && (activeOrderPage.value.data.statusValue === 2 || activeOrderPage.value.data.status === "待入库")),
);
const orderGoodsDemoRows = [
  { spuName: "Dell Latitude 5440 笔记本", skuCode: "DL-5440-I5-16-512", skuName: "Latitude 5440 i5 / 16G / 512G", specModel: "i5 / 16G / 512G SSD", purchaseQuantity: 5, purchaseAmount: 4400, lastPurchasePrice: 4350, salePrice: 5000, discountPrice: 4900, limitPrice: 4800, stock: 12, goodsStatus: "正常", warehouseName: "成都中心仓", firstInboundDate: "2026-09-20", turnoverMonths: 1, inboundQuantity: 5 },
  { spuName: "HP ProBook 450 G10 笔记本", skuCode: "HP-450G10-I5-16", skuName: "ProBook 450 G10 i5 / 16G / 512G", specModel: "i5 / 16G / 512G SSD", purchaseQuantity: 4, purchaseAmount: 5300, lastPurchasePrice: 5200, salePrice: 6000, discountPrice: 5850, limitPrice: 5700, stock: 9, goodsStatus: "正常", warehouseName: "成都中心仓", firstInboundDate: "2026-09-20", turnoverMonths: 1, inboundQuantity: 4 },
  { spuName: "Mac mini M2 台式机", skuCode: "APPLE-MM-M2-16-512", skuName: "Mac mini M2 / 16G / 512G", specModel: "M2 / 16G / 512G SSD", purchaseQuantity: 3, purchaseAmount: 7200, lastPurchasePrice: 7100, salePrice: 8000, discountPrice: 7800, limitPrice: 7600, stock: 7, goodsStatus: "正常", warehouseName: "华东中转仓", firstInboundDate: "2026-09-22", turnoverMonths: 2, inboundQuantity: 3 },
  { spuName: "Dell P2723QE 显示器", skuCode: "DL-P2723QE-27-4K", skuName: "P2723QE 27英寸 4K显示器", specModel: "27英寸 / 4K / USB-C", purchaseQuantity: 6, purchaseAmount: 3500, lastPurchasePrice: 3450, salePrice: 4000, discountPrice: 3900, limitPrice: 3800, stock: 20, goodsStatus: "正常", warehouseName: "成都中心仓", firstInboundDate: "2026-09-21", turnoverMonths: 1, inboundQuantity: 6 },
  { spuName: "ThinkCentre neo 50q 主机", skuCode: "TC-N50Q-I5-16-512", skuName: "ThinkCentre neo 50q i5 / 16G / 512G", specModel: "i5 / 16G / 512G SSD", purchaseQuantity: 8, purchaseAmount: 3150, lastPurchasePrice: 3100, salePrice: 3600, discountPrice: 3500, limitPrice: 3400, stock: 15, goodsStatus: "正常", warehouseName: "成都中心仓", firstInboundDate: "2026-09-23", turnoverMonths: 2, inboundQuantity: 8 },
  { spuName: "Surface Laptop Go 3 笔记本", skuCode: "MS-SLG3-I5-16-256", skuName: "Surface Laptop Go 3 i5 / 16G / 256G", specModel: "i5 / 16G / 256G SSD", purchaseQuantity: 5, purchaseAmount: 6300, lastPurchasePrice: 6200, salePrice: 7000, discountPrice: 6850, limitPrice: 6600, stock: 11, goodsStatus: "正常", warehouseName: "华东中转仓", firstInboundDate: "2026-09-24", turnoverMonths: 2, inboundQuantity: 5 },
];
const activeOrderGoods = computed(() =>
  activeOrderPage.value?.data?.code === "XSDD-202608-02792"
    ? [...goods.value, ...orderGoodsDemoRows]
    : goods.value,
);
// Prototype-only choices; actual shops come from the existing shop configuration.
const huaweiShopOptions = [{ id: "demo-hw-shop-1", shopName: "演示店铺", shopNo: "DEMO001" }];
const showHuaweiReporting = computed(() => orderDraft.type === "purchase");
const hasHuaweiShop = computed(() => Boolean(orderDraft.hwShopConfigId));
const huaweiShopDisplay = computed(() => {
  if (!hasHuaweiShop.value) return "—";
  const shop = huaweiShopOptions.find(item => item.id === orderDraft.hwShopConfigId);
  const name = orderDraft.hwShopName || shop?.shopName;
  const no = orderDraft.hwShopNo || shop?.shopNo;
  return name && no ? `${name}-${no}` : name || no || "—";
});
function handleHuaweiShopChange(id) {
  const shop = huaweiShopOptions.find(item => item.id === id);
  orderDraft.hwShopName = shop?.shopName || "";
  orderDraft.hwShopNo = shop?.shopNo || "";
}
function loadHuaweiShop(source = {}) {
  orderDraft.hwShopConfigId = source.hwShopConfigId ?? "";
  orderDraft.hwShopName = source.hwShopName || "";
  orderDraft.hwShopNo = source.hwShopNo || "";
}
const orderGoodsDefaultVisibleCount = 5;
const orderGoodsExpanded = ref(false);
const visibleOrderGoods = computed(() => {
  if (!orderPageReadonly.value || orderGoodsExpanded.value) return activeOrderGoods.value;
  return activeOrderGoods.value.slice(0, orderGoodsDefaultVisibleCount);
});
const saleOrderGoodsColumnOptions = [
  { key: "limitPrice", label: "销售限价" },
  { key: "discountPrice", label: "折扣单价" },
  { key: "deliveryMode", label: "交货单生成方式" },
  { key: "partialOutbound", label: "允许部分出库" },
  { key: "inventorySource", label: "库存来源" },
  { key: "internalTrade", label: "内部交易配置" },
  { key: "occupiedStock", label: "当前占用库存" },
  { key: "deliveryQuantity", label: "已生成交货单数量" },
  { key: "outboundQuantity", label: "已出库数量" },
  { key: "outboundWarehouse", label: "出库仓库" },
  { key: "prc", label: "PRC" },
  { key: "remark", label: "备注" },
];
const purchaseOrderGoodsColumnOptions = [
  { key: "firstInboundDate", label: "首批入库时间" },
  { key: "turnoverMonths", label: "预计周转/月" },
  { key: "inboundQuantity", label: "已入库数量" },
  { key: "lastPurchasePrice", label: "上次采购单价" },
  { key: "warehouseName", label: "入库仓库" },
  { key: "huaweiCode", label: "华为商品编码", huaweiOnly: true },
  { key: "huaweiEnabled", label: "启用华为报量", huaweiOnly: true },
  { key: "remark", label: "备注" },
];
const defaultOrderGoodsColumns = {
  sale: ["limitPrice", "discountPrice", "inventorySource", "occupiedStock", "outboundWarehouse"],
  purchase: ["firstInboundDate", "turnoverMonths", "inboundQuantity", "lastPurchasePrice", "warehouseName"],
};
const orderGoodsColumnPreferences = reactive({
  sale: [...defaultOrderGoodsColumns.sale],
  purchase: [...defaultOrderGoodsColumns.purchase],
});
const orderGoodsColumnOptions = computed(() => {
  const options = orderDraft.type === "purchase" ? purchaseOrderGoodsColumnOptions : saleOrderGoodsColumnOptions;
  return options.filter((item) => !item.huaweiOnly || hasHuaweiShop.value);
});
const selectedOrderGoodsColumns = computed({
  get: () => orderGoodsColumnPreferences[orderDraft.type] || [],
  set: (value) => {
    orderGoodsColumnPreferences[orderDraft.type] = [...value];
  },
});
function showOrderGoodsColumn() {
  return true;
}
function resetOrderGoodsColumns() {
  orderGoodsColumnPreferences[orderDraft.type] = [...defaultOrderGoodsColumns[orderDraft.type]];
  ElMessage.success("已恢复当前订单类型的默认商品列");
}
const orderBusinessTypeCascaderOptions = [
  {
    value: "distribution",
    label: "分销业务",
    children: [
      { value: "产品导向分销", label: "产品导向分销" },
      { value: "订单导向分销", label: "订单导向分销" },
    ],
  },
  {
    value: "fa",
    label: "FA业务",
    children: [
      { value: "FA-以销定采", label: "FA-以销定采" },
      { value: "FA-囤货分销", label: "FA-囤货分销" },
    ],
  },
  {
    value: "project",
    label: "项目业务",
    children: [
      { value: "A类", label: "A类" },
      { value: "B类", label: "B类" },
    ],
  },
];
const orderBusinessParentMap = {
  产品导向分销: ["distribution", "分销业务"],
  订单导向分销: ["distribution", "分销业务"],
  "FA-以销定采": ["fa", "FA业务"],
  "FA-囤货分销": ["fa", "FA业务"],
  A类: ["project", "项目业务"],
  B类: ["project", "项目业务"],
};
const orderBusinessPath = computed({
  get: () => [orderBusinessParentMap[orderDraft.businessType]?.[0] || "distribution", orderDraft.businessType],
  set: (value) => {
    orderDraft.businessType = value?.[1] || "";
  },
});
const orderBusinessTypeDisplay = computed(() => {
  const parent = orderBusinessParentMap[orderDraft.businessType]?.[1] || "分销业务";
  return `${parent} / ${orderDraft.businessType}`;
});
const saleCreationMethodRules = {
  订单导向分销: [
    ["contract", "通过合同新建订单"],
    ["budget_later", "通过预算新建订单，后补合同"],
    ["budget_no_contract", "通过预算新建订单，无需合同"],
  ],
  产品导向分销: [
    ["joint_audit", "合同和订单一起审核"],
    ["order_first", "先提交订单，后补合同"],
    ["contract_first", "先提交合同，订单暂存草稿"],
    ["contract", "通过合同新建订单"],
    ["no_contract", "仅审核订单，无需合同"],
  ],
  "FA-以销定采": [
    ["contract", "通过合同新建订单"],
    ["no_contract", "仅审核订单，无需合同"],
  ],
  "FA-囤货分销": [
    ["joint_audit", "合同和订单一起审核"],
    ["order_first", "先提交订单，后补合同"],
    ["contract_first", "先提交合同，订单暂存草稿"],
    ["contract", "通过合同新建订单"],
    ["no_contract", "仅审核订单，无需合同"],
  ],
  A类: [
    ["contract", "通过合同新建订单"],
    ["budget_later", "通过预算新建订单，后补合同"],
    ["budget_no_contract", "通过预算新建订单，无需合同"],
  ],
  B类: [
    ["contract", "通过合同新建订单"],
    ["budget_later", "通过预算新建订单，后补合同"],
    ["budget_no_contract", "通过预算新建订单，无需合同"],
  ],
};
const purchaseCreationMethodRules = {
  订单导向分销: [["contract", "通过合同新建订单"]],
  产品导向分销: [["contract", "通过合同新建订单"]],
  "FA-以销定采": [
    ["contract", "通过合同新建订单"],
    ["no_contract", "仅审核订单，无需合同"],
  ],
  "FA-囤货分销": [["contract", "通过合同新建订单"]],
  A类: [["contract", "通过合同新建订单"]],
  B类: [["contract", "通过合同新建订单"]],
};
const orderCreationMethodOptions = computed(() => {
  const rules = orderDraft.type === "purchase" ? purchaseCreationMethodRules : saleCreationMethodRules;
  return (rules[orderDraft.businessType] || []).map(([value, label]) => ({ value, label }));
});
const orderCreationMethodDisplay = computed(
  () =>
    orderCreationMethodOptions.value.find(
      (item) => item.value === orderDraft.creationMethod,
    )?.label || "—",
);
const orderUsesExistingContract = computed(() => orderDraft.creationMethod === "contract" && !!orderDraft.contractCode);
function orderFieldLocked(field) {
  const page = activeOrderPage.value;
  const data = page?.data || {};
  if (data.isModify) return true;
  const hasBudget = !!orderDraft.budgetCode;
  const hasContract = !!orderDraft.contractCode;
  const stockType = ["产品导向分销", "FA-囤货分销"].includes(orderDraft.businessType);
  if (orderDraft.type === "purchase") {
    if (field === "partyName") return hasContract || (hasBudget && orderDraft.entrySource !== "budget" && stockType);
    if (field === "ownerName") return hasBudget && orderDraft.businessType === "产品导向分销";
    if (field === "billTime") return hasContract;
    if (field === "businessLine") return hasBudget && stockType && !!orderDraft.businessLine;
    return false;
  }
  const isEdit = page?.orderPageMode === "edit";
  const saveType = String(data.saveType ?? ({ joint_audit: 4, contract_first: 3 })[orderDraft.creationMethod] ?? "");
  const jointEdit = isEdit && ["3", "4"].includes(saveType);
  const status = data.contractStatus;
  const jointLocked = jointEdit && ![-1, -2, 10, 11, 0, 23].includes(status);
  const fromFixedBudget = hasBudget && ["订单导向分销", "A类", "B类"].includes(orderDraft.businessType);
  if (field === "businessType") return !!data.isHuaweiEdit || (jointEdit && ![-1, -2, 10, 11].includes(status));
  if (field === "creationMethod") return isEdit && (["3", "4"].includes(saveType) ? ![-1, -2, 10, 11].includes(status) : true);
  if (field === "partyName") return fromFixedBudget || !!data.isHuaweiEdit || hasContract || jointLocked;
  if (field === "ownerName") return !orderDraft.partyName || fromFixedBudget || jointLocked;
  if (["budgetCode", "contractCode"].includes(field)) return jointLocked;
  if (field === "entity") return jointLocked || !!data.hasApprovingOrApprovedInternalTrade;
  if (field === "billTime") return ["订单导向分销", "A类", "B类"].includes(orderDraft.businessType) && !hasBudget && orderDraft.entrySource !== "budget";
  if (field === "businessLine") return !orderDraft.ownerName;
  return false;
}
const showSavedOrderContract = computed(() => {
  const page = activeOrderPage.value;
  const flag = page?.data?.isFrameworkAgreement;
  return page?.orderPageMode === "detail" && !!(flag || flag === 0);
});
const savedOrderContractFields = computed(() => {
  const row = activeOrderPage.value?.data || {};
  const flag = row.isFrameworkAgreement;
  const value = (v) => v === undefined || v === null || v === "" ? "—" : v;
  const fields = [{ label: "是否适用框架协议", value: flag == 1 ? "是" : flag === 0 ? "否" : "—" }];
  if (flag == 1) fields.push({ label: "框架协议编号", value: value(row.frameworkAgreementCode), copy: true });
  if (flag !== 1) {
    fields.push({ label: "是否有已审批的单项合同", value: row.isContractApproved == 1 ? "是" : row.isContractApproved === 0 ? "否" : row.isContractApproved === 2 ? "无需合同" : "—" });
    if (row.isContractApproved === 1) {
      fields.push({ label: "是否涉密项目", value: row.isConfidential == 1 ? "是" : row.isConfidential === 0 ? "否" : "—" });
      if (row.isConfidential === 0) fields.push(
        { label: "合同编号", value: value(row.contractCode), copy: true },
        { label: "合同评审链接", value: value(row.contractAddress), copy: true },
        { label: "合同名称", value: value(row.contractName) },
        { label: "签署日期", value: value(row.signTime ? String(row.signTime).slice(0, 10) : "") },
        { label: "合同备注", value: value(row.contractRemark) },
      );
    }
  }
  return fields;
});
const savedOrderContractNumber = computed(() => showGeneratedSaleContract.value ? "05" : "04");
const orderFollowupNumber = computed(() => String(4 + Number(showGeneratedSaleContract.value) + Number(showSavedOrderContract.value)).padStart(2, "0"));
async function copySavedOrderContractValue(value) {
  if (!value || value === "—") return;
  try { await navigator.clipboard.writeText(String(value)); ElMessage.success("已复制"); }
  catch { ElMessage.warning("复制失败，请手动选中文字复制"); }
}
const showGeneratedSaleContract = computed(
  () =>
    orderDraft.type === "sale" &&
    ["joint_audit", "contract_first"].includes(orderDraft.creationMethod),
);
const showOrderContract = computed(
  () => !["no_contract", "budget_no_contract"].includes(orderDraft.creationMethod),
);
const orderContractOptions = computed(() =>
  contractRows.value.filter(
    (item) => item.type === orderDraft.type && item.status === "已生效" && item.contractMode !== "change",
  ),
);
const showOrderBudget = computed(() => {
  if (orderDraft.entrySource === "budget" || orderDraft.budgetCode) return orderDraft.creationMethod !== "no_contract";
  if (orderDraft.type === "purchase") return orderDraft.businessType !== "产品导向分销" && orderDraft.businessType !== "FA-囤货分销";
  if (["产品导向分销", "FA-囤货分销"].includes(orderDraft.businessType)) return false;
  return orderDraft.creationMethod !== "no_contract";
});
const showProjectFollowup = computed(() => ["订单导向分销", "A类", "B类"].includes(orderDraft.businessType));
const showCapitalOccupied = computed(() => ["FA-以销定采", "FA-囤货分销", "B类"].includes(orderDraft.businessType));
const orderContractHandlingText = computed(() => {
  if (orderDraft.type !== "sale")
    return showOrderContract.value ? "" : "该业务类型允许仅审核订单，无需合同";
  return {
    joint_audit: "本次填写合同信息，合同与销售订单一起提交审批",
    order_first: "先提交销售订单，合同将在后续流程补充",
    contract_first: "先提交销售合同，销售订单暂存为草稿",
    budget_later: "本次依据预算创建销售订单，合同将在后续流程补充",
    budget_no_contract: "本次依据预算创建销售订单，不生成销售合同",
    no_contract: "该订单独立审批，不生成销售合同",
  }[orderDraft.creationMethod] || "";
});
const orderEntrySourceLabel = computed(() => ({
  list: "订单列表独立创建",
  budget: "预算单发起",
  contract: "合同发起",
}[orderDraft.entrySource] || "订单列表独立创建"));
const orderTotalQuantity = computed(() =>
  activeOrderGoods.value.reduce((sum, row) => sum + Number(row.purchaseQuantity || 0), 0),
);
const orderTotalAmount = computed(() =>
  activeOrderGoods.value.reduce(
    (sum, row) =>
      sum +
      Number(row.purchaseQuantity || 0) *
        Number(
          orderDraft.type === "purchase" ? row.purchaseAmount : row.salePrice,
        ),
    0,
  ),
);
const orderAssociationReady = computed(() => {
  if (orderDraft.creationMethod === "contract") return !!orderDraft.contractCode;
  if (["budget_later", "budget_no_contract"].includes(orderDraft.creationMethod)) return !!orderDraft.budgetCode;
  return true;
});
const orderModules = computed(() => [
  {
    id: "order-basic",
    order: "01",
    label: "基础信息",
    status:
      orderAssociationReady.value &&
      orderDraft.partyName &&
       orderDraft.ownerName
        ? "已完成"
        : "待完善",
  },
  {
    id: "order-delivery",
    order: "02",
    label: orderDraft.type === "purchase" ? "结算与到货" : "结算与履约",
    status:
      orderAssociationReady.value &&
      (orderDraft.type === "purchase" ||
        (orderDraft.address && orderDraft.contact && orderDraft.phone))
        ? "已完成"
        : "待完善",
  },
  {
    id: "order-goods",
    order: "03",
    label: orderDraft.type === "purchase" ? "采购明细" : "销售明细",
    status: goods.value.length ? "已完成" : "待完善",
  },
  ...(showGeneratedSaleContract.value
    ? [
        {
          id: "order-contract-info",
          order: "04",
          label: "销售合同信息",
          status:
            orderDraft.signatureLocation && orderDraft.settlementTerms
              ? "已完成"
              : "待完善",
        },
      ]
    : []),
  ...(showSavedOrderContract.value ? [{ id: "order-saved-contract-info", order: savedOrderContractNumber.value, label: "订单合同信息", status: "已保存" }] : []),
  ...(orderPageReadonly.value && orderDraft.type === "purchase"
    ? [
        {
          id: "order-followup-documents",
          order: orderFollowupNumber.value,
          label: "后续业务单据",
          status: "已生成",
        },
      ]
    : []),
  ...(orderPageReadonly.value && orderDraft.type === "sale"
    ? [
        {
          id: "order-followup-documents",
          order: orderFollowupNumber.value,
          label: "后续业务单据",
          status: "已生成",
        },
        {
          id: "order-customer-credit",
          order: String(Number(orderFollowupNumber.value) + 1).padStart(2, "0"),
          label: "客户资信信息",
          status: "2项异常",
        },
      ]
    : []),
]);
const contractDetailModules = computed(() => {
  const purchase = activeContractPage.value?.data?.type === "purchase";
  const saleAutoTask =
    !purchase && activeContractPage.value?.data?.contractMode !== "framework";
  const hasChangeSection =
    activeContractPage.value?.data?.status === "已生效" &&
    activeContractChangeRecords.value.length;
  const approvalOrder = 6 + (saleAutoTask ? 1 : 0) + (hasChangeSection ? 1 : 0);
  const approvalStatus =
    activeContractPage.value?.data?.status === "审批中" ? "审批中" : "已完成";
  return [
    { order: "01", label: "基础信息", status: "已完成" },
    { order: "02", label: "关联单据", status: "1项" },
    {
      order: "03",
      label: purchase ? "采购清单" : "销售清单",
      status: `${goods.value.length}项`,
    },
    { order: "04", label: "合同信息", status: "已完成" },
    ...(purchase || saleAutoTask
      ? [
          {
            order: "05",
            label: "后续任务",
            status: purchase
              ? `${purchaseOrderTasks.value.length}项`
              : activeContractPage.value?.data?.autoCreateSaleOrder === false
                ? "未开启"
                : "已开启",
          },
        ]
      : []),
    ...(!purchase
      ? [
          {
            order: saleAutoTask ? "06" : "05",
            label: "客户资信信息",
            status: "2项异常",
          },
        ]
      : []),
    ...(hasChangeSection
      ? [
          {
            order: String(approvalOrder - 1).padStart(2, "0"),
            label: "合同变更记录",
            status: String(activeContractChangeRecords.value.length) + "项",
          },
        ]
      : []),
    ...(activeContractPage.value?.data?.status !== "待提交"
      ? [
          {
            order: String(approvalOrder).padStart(2, "0"),
            label: "审批进度",
            status: approvalStatus,
          },
          {
            order: String(approvalOrder + 1).padStart(2, "0"),
            label: "审批评论",
            status: `${approvalComments.value.length}条`,
          },
        ]
      : [
          {
            order: String(approvalOrder).padStart(2, "0"),
            label: "审批进度",
            status: approvalStatus,
          },
        ]),
  ];
});
const contractApprovalSectionNumber = computed(() => {
  const purchase = activeContractPage.value?.data?.type === "purchase";
  const saleAutoTask =
    !purchase && activeContractPage.value?.data?.contractMode !== "framework";
  const hasChangeSection =
    activeContractPage.value?.data?.status === "已生效" &&
    activeContractChangeRecords.value.length;
  return String(6 + (saleAutoTask ? 1 : 0) + (hasChangeSection ? 1 : 0)).padStart(2, "0");
});
const contractCommentSectionNumber = computed(() =>
  String(Number(contractApprovalSectionNumber.value) + 1).padStart(2, "0"),
);
const contractDetailBillTime = computed(() => {
  const value = activeContractPage.value?.data?.billTime;
  return value === null || value === undefined || value === "" ? "—" : `${value} 天`;
});
const contractDetailBillValue = computed(() => {
  const value = activeContractPage.value?.data?.billTime;
  return value === null || value === undefined || value === "" ? "—" : value;
});
const contractElectronicSealReady = computed(() => {
  const contract = activeContractPage.value?.data;
  if (!contract || contract.status !== "已生效") return false;
  if (contract.printingMethod === "线下用印") return false;
  return contract.autoSeal !== false;
});
const currentContractDetailModuleLabel = computed(
  () =>
    contractDetailModules.value[currentContractDetailModule.value]?.label ||
    "基础信息",
);
const budgetModules = computed(() => [
  { id: "basic", order: "01", label: "基础信息", kind: "核心" },
  { id: "plan", order: "02", label: "预算计划 / 收益测算", kind: "核心" },
  { id: "goods", order: "03", label: "采销明细", kind: "核心" },
  ...(mode.value === "detail"
    ? [{ id: "related", order: "04", label: "关联单据", kind: "辅助" }]
    : []),
  ...(mode.value === "detail"
    ? [
        {
          id: "approval-progress",
          order: "05",
          label: "审批进度",
          kind: "辅助",
        },
        {
          id: "approval-comments",
          order: "06",
          label: "审批评论",
          kind: "辅助",
        },
      ]
    : []),
  ...(mode.value === "audit"
    ? [
        {
          id: "approval-progress",
          order: "04",
          label: "审批进度",
          kind: "辅助",
        },
        {
          id: "approval-comments",
          order: "05",
          label: "审批评论",
          kind: "辅助",
        },
      ]
    : []),
]);
const currentBudgetModuleLabel = computed(
  () =>
    budgetModules.value.find((item) => item.id === activeSection.value)
      ?.label || "基础信息",
);
const activeContractEditPage = computed(() => {
  const tab = tabs.value.find((x) => x.key === activeTab.value);
  return ["create", "edit"].includes(tab?.contractPageMode) ? tab : null;
});
const activeSupplierPage = computed(() => {
  const tab = tabs.value.find((x) => x.key === activeTab.value);
  return tab?.supplierPage ? tab : null;
});
const supplierAmounts = [
  { label: "预付金额", value: "¥20,041.00" },
  { label: "应付金额", value: "¥58,132.00" },
  { label: "应收货票", value: "¥1,898.00" },
  { label: "供应商价保", value: "¥14,842.00" },
  { label: "供应商销售价保", value: "¥208.00" },
  { label: "可用抵扣", value: "¥1.00" },
  { label: "应收价保", value: "¥224.00" },
  { label: "应收奖励", value: "¥0.00" },
];
const supplierTransitRows = [
  {
    spu: "ThinkPad X1 笔记本",
    skuCode: "TP-X1C-U7-32-1T",
    sku: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
    quantity: 20,
    amount: "¥218,000.00",
    arrival: "2026-09-15",
  },
  {
    spu: "ThinkBook 16+ 笔记本",
    skuCode: "TB16-U5-32-1T",
    sku: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
    quantity: 10,
    amount: "¥81,000.00",
    arrival: "2026-09-20",
  },
];
const isEditing = computed(() => ["create", "edit"].includes(mode.value));
const modeLabel = computed(
  () =>
    ({
      create: "新建预算",
      edit: "编辑预算",
      detail: "预算详情",
      audit: "预算审核",
    })[mode.value],
);
const documentTitle = computed(() =>
  mode.value === "create"
    ? "新建分销产品预算"
    : mode.value === "edit"
      ? "编辑分销产品预算"
      : mode.value === "audit"
        ? "预算单审批"
        : documentData.code,
);
const showAuditDialog = computed({
  get: () => !!auditDialog.value,
  set: (v) => {
    if (!v) auditDialog.value = "";
  },
});
function statusType(status) {
  return { 审批中: "warning", 审批完成: "success", 草稿: "info" }[status];
}
function resetAdvancedSearch() {
  Object.assign(advancedFilters, {
    code: "",
    owner: "",
    supplier: "",
    type: "",
    status: "",
    dateRange: [],
  });
}
function applyAdvancedSearch() {
  advancedSearchVisible.value = false;
  ElMessage.success("已应用高级搜索条件");
}
function openModificationRecords(row) {
  modificationBudget.value = row;
  modificationRecords.value = [
    {
      version: "V2",
      field: "预计销售收入",
      before: "¥498,000.00",
      after: row.revenue,
      user: "周敏",
      time: "2026-08-18 09:20",
    },
    {
      version: "V2",
      field: "最长销售周期",
      before: "60天",
      after: "45天",
      user: "周敏",
      time: "2026-08-18 09:20",
    },
    {
      version: "V1",
      field: "供应商",
      before: "成都星海科技有限公司",
      after: row.supplier,
      user: row.owner,
      time: "2026-08-17 16:42",
    },
  ];
  modificationVisible.value = true;
}
function revertBudget(row) {
  row.status = "草稿";
  ElMessage.success("审批已撤销，预算单已回到草稿状态");
}
function checkContractPrecondition(row, type) {
  contractDraft.budget = row;
  contractDraft.type = type;
  contractDraft.enterprise = type === "purchase" ? row.supplier || "" : row.customer || "";
  contractDraft.responsible = row.purchaseResponsiblePeopleName || row.owner || "";
  contractDraft.typeLabel = type === "purchase" ? "采购合同" : "销售合同";
  contractChecks.value = [
    { label: "预算单已审批完成", passed: row.status === "审批完成" },
    { label: "预算单仍在有效期内", passed: true },
    { label: "采销明细完整且金额有效", passed: true },
    {
      label: `${type === "purchase" ? "供应商" : "客户"}信息已维护`,
      passed: !!row.supplier,
    },
    {
      label: `不存在重复的${type === "purchase" ? "采购" : "销售"}合同申请`,
      passed: true,
    },
  ];
  contractDraft.passed = contractChecks.value.every((x) => x.passed);
  contractPreconditionVisible.value = true;
}
function createContractDraft() {
  contractPreconditionVisible.value = false;
  openContractDraft(contractDraft.budget, contractDraft.type);
}
function contractFieldDefaults(type) {
  const purchase = type === "purchase";
  return {
    billTime: 30,
    taxRate: "13%",
    payWay: purchase ? "货到付款" : "款到发货",
    signingLocation: purchase ? "成都" : "绵阳市涪城区",
    settlementTrigger: purchase ? "甲方收到货物并验收合格通过" : "乙方发货",
    settlementPaymentMethod: "转账",
    settlementPercent: 100,
    printingMethod: "电子用印",
    printingSituation: "双方用印",
    sealRequirements: "合同专用章",
    otherSealRemark: "",
    autoSeal: true,
    deliveryDays: 7,
    deliveryTrigger: "合同生效",
    deliveryRequirement: "按销售订单约定交付",
    transportMethod: "物流运输",
    technicalServiceRequired: "不需要",
    installationRequired: "不需要",
    installationProvider: "乙方",
    warrantyProvider: "厂商",
    warrantyTerms: "按厂商规定执行",
    technicalServiceRemark: "",
    address: "成都市高新区天府大道",
    contact: "王经理",
    phone: "13800000000",
    shippingAddressList: [
      { contact: "张三", phone: "18425652358", provinceCityDistrict: "北京市 / 北京市 / 朝阳区", receiveAddress: "三里乡" },
      { contact: "王经理", phone: "13800000000", provinceCityDistrict: "四川省 / 成都市 / 高新区", receiveAddress: "天府大道" },
    ],
    invoiceTrigger: "甲方支付全款",
    invoiceDays: 7,
    invoiceType: "专票",
    needMail: false,
    receiveInfo: "",
    remark: "",
  };
}
function prepareContractDraft(row, type) {
  Object.assign(contractDraft, contractFieldDefaults(type));
  contractDraft.budget = row;
  contractDraft.type = type;
  contractDraft.typeLabel = type === "purchase" ? "采购合同" : "销售合同";
  contractDraft.step = "base";
  contractDraft.contractMode = "generated";
  contractDraft.contractCode = "";
  contractWorkingFiles.value = [];
  contractOtherFiles.value = [];
  orderProofFiles.value = [];
}
function openContractDraft(row, type) {
  const key = `contract-create-${type}-${row.code}`;
  if (!tabs.value.some((x) => x.key === key))
    tabs.value.push({
      key,
      title: `创建${type === "purchase" ? "采购" : "销售"}合同`,
      closable: true,
      contractPageMode: "create",
      contractType: type,
      data: { budget: row },
    });
  activeTab.value = key;
  activeView.value = "contract";
  contractPageMode.value = "create";
  prepareContractDraft(row, type);
  contractRelatedOrders.value = [];
}
function openContractPrototype() {
  switchView("contract");
}
function openAiContractRecognition() {
  ElMessage.info("与原AI识别内容一致");
}
function openFrameworkAgreementDialog() {
  frameworkAgreementVisible.value = true;
}
function openContractManagementRow(row, pageMode = "detail") {
  if (row.documentType === "change") {
    const originalContract = contractRows.value.find(
      (item) => item.code === row.sourceContractCode,
    );
    return openContractChangePage(pageMode, {
      ...(originalContract || row),
      changeCode: row.code,
      changeStatus: row.status,
      changeSealStatus: row.changeSealStatus || "",
      changeBeforeAmount: row.changeBeforeAmount,
      changeAdjustmentAmount: row.changeAdjustmentAmount,
      changeAfterAmount: row.changeAfterAmount || row.amount,
      changedGoodsCount: row.changedGoodsCount,
      originalSignedAmount: row.originalSignedAmount || originalContract?.originalSignedAmount,
      appliedAt: row.appliedAt,
      effectiveAt: row.effectiveAt,
      documentType: "change",
    });
  }
  openContractPage(pageMode, row.type, row);
}
function openLinkedOrderByContract(row) {
  if (!row?.orderCode || row.orderCode === "-") return;
  openOrderDetail(
    { ...row, code: row.orderCode },
    row.type === "purchase" ? "purchase" : "sale",
  );
}
function openContractPage(pageMode, type, row = null) {
  const budget =
      budgets.value.find((x) => x.code === row?.budgetCode) || budgets.value[1],
    suffix = row?.code || Date.now(),
    pageIdentity = pageMode === "detail" && row?.status === "审批中" ? "audit" : pageMode,
    key = `contract-${pageIdentity}-${suffix}`,
    contractPageData = {
      ...contractFieldDefaults(type),
      ...(row || {}),
      budget,
      files: row?.files || contractFiles.value,
      otherFiles: row?.otherFiles || contractDetailOtherFiles.value,
    };
  if (!tabs.value.some((x) => x.key === key))
    tabs.value.push({
      key,
      title:
        pageMode === "create"
          ? `创建${type === "purchase" ? "采购" : "销售"}合同`
          : `${type === "purchase" ? "采购合同" : "销售合同"}${
              pageMode === "edit" ? "编辑" : row?.status === "审批中" ? "审批" : "详情"
            }-${row.code.slice(-6)}`,
      closable: true,
      contractPageMode: pageMode,
      contractType: type,
      data: contractPageData,
    });
  activeTab.value = key;
  activeView.value = "contract";
  contractPageMode.value = pageMode;
  if (pageMode === "detail") {
    contractSourceOrderPanels.value = [];
    activeContractHistoryRecord.value = contractChangeRecords.value.find(
      (record) => record.sourceContractCode === row?.code,
    )?.code || "";
    return;
  }
  prepareContractDraft(budget, type);
  Object.assign(contractDraft, contractFieldDefaults(type), row || {});
  contractDraft.budget = budget;
  contractDraft.type = type;
  contractDraft.typeLabel = type === "purchase" ? "采购合同" : "销售合同";
  contractDraft.responsible = row?.responsible || row?.owner || contractDraft.responsible;
  contractDraft.contractCode = row?.code || "";
  contractDraft.contractMode = row?.contractMode || "generated";
  contractDraft.frameworkCode = row?.frameworkCode || "";
  contractDraft.billTime = row?.billTime ?? 30;
  if (type === "purchase" && row?.orderCode && row.orderCode !== "-")
    contractRelatedOrders.value = [
      {
        code: row.orderCode,
        type: "采购订单",
        createMode: "合同创建",
        enterprise: row.enterprise,
        amount: row.amount,
        status: "已完成",
        created: row.created,
      },
    ];
  else contractRelatedOrders.value = [];
}
function openBudgetChangePreview() {
  budgetChangePreviewReadonly.value = false;
  budgetChangePreviewVisible.value = true;
}
function openBudgetChangeRecord() {
  budgetChangePreviewReadonly.value = true;
  budgetChangePreviewVisible.value = true;
}
function confirmBudgetChangeSubmit() {
  if (!budgetChangeReason.value.trim()) {
    ElMessage.warning("请填写修改原因");
    return;
  }
  const missingContractProduct = budgetPreviewContractGroups.value
    .flatMap(group => group.products)
    .find(product => !product.selectedContracts.length);
  if (missingContractProduct) {
    ElMessage.warning(`商品${missingContractProduct.skuName}至少选择一个关联合同编号`);
    return;
  }
  budgetChangePreviewVisible.value = false;
  dirty.value = false;
  ElMessage.success("预算修改已提交审批；审批通过后将按商品及所选合同编号通知对应合同负责人");
}
function resetContractChangeGoods(contract = activeContractChangePage.value?.data) {
  const isPurchase = contract?.type === "purchase";
  contractChangeGoods.value = [
    {
      id: 1,
      changeType: "修改",
      spuName: "ThinkPad X1 笔记本",
      skuCode: "TP-X1C-U7-32-1T",
      skuName: "ThinkPad X1 Carbon Ultra 7 / 32G / 1TB",
      specModel: "Ultra 7 / 32G / 1TB / 黑色",
      originalQuantity: isPurchase ? 28 : 20,
      quantity: isPurchase ? 30 : 20,
      originalPrice: isPurchase ? 10900 : 13200,
      price: isPurchase ? 10800 : 12600,
      limitPrice: "¥12,800.00",
      externalPurchaseQuantity: 28,
      currentStockQuantity: 0,
      usedStockQuantity: 0,
      stockUnitCost: "¥0.00",
      priceProtection: "¥0.00",
      priceProtectionDate: "—",
      deliveryOrderMode: "自动生成",
      partialOutboundAllowed: "不允许",
      outboundWarehouse: "成都中心仓",
      budgetQuantity: 30,
      availableQuantity: 30,
      lastPurchasePrice: "¥10,950.00",
      referenceSalePrice: "¥13,200.00",
      saleCycle: 40,
      isNew: false,
    },
    {
      id: 2,
      changeType: isPurchase ? "新增" : "修改",
      spuName: "ThinkBook 16+ 笔记本",
      skuCode: "TB16-U5-32-1T",
      skuName: "ThinkBook 16+ Ultra 5 / 32G / 1TB",
      specModel: "Ultra 5 / 32G / 1TB / 灰色",
      originalQuantity: isPurchase ? 0 : 10,
      quantity: isPurchase ? 2 : 10,
      originalPrice: isPurchase ? 0 : 9200,
      price: isPurchase ? 9800 : 9160,
      limitPrice: "¥9,200.00",
      externalPurchaseQuantity: 0,
      currentStockQuantity: 6,
      usedStockQuantity: 2,
      stockUnitCost: "¥8,100.00",
      priceProtection: "¥100.00",
      priceProtectionDate: "2026-10-15",
      deliveryOrderMode: "自动生成",
      partialOutboundAllowed: "不允许",
      outboundWarehouse: "成都中心仓",
      budgetQuantity: 12,
      availableQuantity: isPurchase ? 4 : "—",
      lastPurchasePrice: "¥8,300.00",
      referenceSalePrice: "¥9,400.00",
      saleCycle: 30,
      isNew: isPurchase,
    },
  ];
}
function openContractChangePage(pageMode, row = activeContractPage.value?.data) {
  if (!row) return;
  if (row.contractMode === "framework") return ElMessage.info("框架协议不在本次合同变更范围内");
  if (pageMode === "audit") resetApprovalOperationState();
  const suffix = row.code || "new";
  const key = "contract-change-" + pageMode + "-" + suffix;
  if (!tabs.value.some((item) => item.key === key)) {
    const typeLabel = row.typeLabel || (row.type === "purchase" ? "采购合同" : "销售合同");
    const pageTitle =
      pageMode === "audit"
        ? `${typeLabel}变更审批`
        : pageMode === "detail"
          ? `${typeLabel}变更详情`
          : `${typeLabel}变更`;
    tabs.value.push({
      key,
      title: `${pageTitle}-${(row.changeCode || row.code || "合同变更").slice(-6)}`,
      closable: true,
      contractChangePageMode: pageMode,
      data: { ...row, originalContractSnapshot: JSON.parse(JSON.stringify(row.originalContractSnapshot || { ...contractFieldDefaults(row.type), ...row })) },
    });
  }
  activeTab.value = key;
  activeView.value = "contract";
  contractChangeWorkbenchCollapsed.value = false;
  currentContractChangeModule.value = "contract-change-reason";
  activeBudgetChangeRecord.value = contractBudgetChangeRecords.value[0]?.code || "";
  contractChangeContractCode.value = `${row.code || (row.type === "purchase" ? "CGHT" : "XSHT")}-BG01`;
  resetContractChangeGoods(row);
  const original = activeContractChangePage.value.data.originalContractSnapshot;
  const current = row.currentContractChange;
  Object.assign(contractChangeTerms, JSON.parse(JSON.stringify(current?.terms || original)));
  Object.assign(contractChangeSeal, {
    printingMethod: original.printingMethod, printingSituation: original.printingSituation,
    sealRequirements: original.sealRequirements, otherSealRemark: original.otherSealRemark,
    autoSeal: original.autoSeal, needMail: original.needMail, receiveInfo: original.receiveInfo,
  });
  if (current?.seal) Object.assign(contractChangeSeal, current.seal);
  contractChangeOtherFiles.value = JSON.parse(JSON.stringify(current?.otherFiles || row.otherFiles || []));
  contractChangeFileMode.value = current?.fileMode || (original.contractMode === 'generated' ? 'generated' : 'upload');
  contractChangeFullInfoExpanded.value = ['current'];
  nextTick(() => contractChangeScrollArea.value?.scrollTo({ top: 0 }));
}
function openContractChangeRecord(row) {
  const originalContract = activeContractPage.value?.data;
  openContractChangePage(row.status === "审批中" ? "audit" : "detail", {
    ...originalContract,
    changeCode: row.code,
    changeStatus: row.status,
    changeSealStatus: row.changeSealStatus || "",
    changeBeforeAmount: row.beforeAmount,
    changeAdjustmentAmount: row.adjustmentAmount,
    changeAfterAmount: row.afterAmount,
    changedGoodsCount: row.changedGoodsCount,
    originalSignedAmount: row.originalSignedAmount || originalContract?.originalSignedAmount,
    appliedAt: row.appliedAt,
    effectiveAt: row.effectiveAt,
    documentType: "change",
  });
}
function contractHistoryIndexLabel(index) {
  return ["一", "二", "三", "四", "五"][index] || String(index + 1);
}
function addContractChangeGoods() {
  contractChangeGoods.value.push({
    id: Date.now(),
    changeType: "新增",
    spuName: "新增商品",
    skuCode: "NEW-SKU-" + String(contractChangeGoods.value.length + 1).padStart(2, "0"),
    skuName: "沿用原新增商品弹窗选择结果",
    specModel: "—",
    originalQuantity: 0,
    quantity: 1,
    originalPrice: 0,
    price: 0,
    limitPrice: "—",
    externalPurchaseQuantity: "—",
    currentStockQuantity: "—",
    usedStockQuantity: "—",
    stockUnitCost: "—",
    priceProtection: "—",
    priceProtectionDate: "—",
    deliveryOrderMode: "—",
    partialOutboundAllowed: "—",
    outboundWarehouse: "—",
    budgetQuantity: "—",
    availableQuantity: "—",
    lastPurchasePrice: "—",
    referenceSalePrice: "—",
    saleCycle: "—",
    isNew: true,
  });
  ElMessage.info("沿用原新增商品弹窗，本次不修改弹窗内容");
}
function removeContractChangeGoods(index) {
  if (!contractChangeGoods.value[index]?.isNew) return;
  contractChangeGoods.value.splice(index, 1);
}
function handleContractChangeFileUpload(file) {
  contractChangeFiles.value.push({
    name: file?.name || "合同变更文件.docx",
    size: file?.size ? `${(file.size / 1024 / 1024).toFixed(1)} MB` : "2.4 MB",
    version: "V2",
    companyTemplate: "否",
    sealConfigured: false,
    sealCount: 0,
    source: "本次变更上传",
  });
  ElMessage.success("合同变更文件已加入");
}
function removeContractChangeFile(row) {
  contractChangeFiles.value = contractChangeFiles.value.filter((item) => item !== row);
}
function generateContractChangeCode() {
  contractChangeContractCode.value = `${activeContractChangePage.value?.data?.code || "HT"}-BG01`;
  ElMessage.success("已生成变更文件编号");
}
function saveContractChangeDraft() {
  ElMessage.success("合同变更草稿已保存");
}
function submitContractChange() {
  if (!contractChangeReason.value.trim()) {
    jumpToContractChangeModule("contract-change-reason");
    ElMessage.warning("请填写修改原因");
    return;
  }
  if (
    contractChangeFileMode.value === "upload" &&
    !contractChangeFiles.value.some((file) => file.source !== "原合同文件")
  ) {
    jumpToContractChangeModule("contract-change-content");
    ElMessage.warning("请上传合同变更文件");
    return;
  }
  ElMessage.success("合同变更已提交新的审批流程");
  openContractChangePage("audit", {
    ...activeContractChangePage.value?.data,
    currentContractChange: JSON.parse(JSON.stringify({
      terms: contractChangeTerms, seal: contractChangeSeal,
      fileMode: contractChangeFileMode.value, otherFiles: contractChangeOtherFiles.value,
    })),
  });
}
function completeContractChangeApproval() {
  if (approvalSubmitting.value) return;
  if (approvalDecision.value === "reject" && !approvalOperationRemark.value.trim()) {
    return ElMessage.warning("请填写驳回原因");
  }
  if (approvalDecision.value === "return") {
    const selectedReturnNodes = approvalReturnNodeRows.filter((node) => node.selected);
    if (!selectedReturnNodes.length) return ElMessage.warning("请至少选择一个退回节点");
    if (!approvalOperationRemark.value.trim()) return ElMessage.warning("请填写退回原因");
  }
  approvalSubmitting.value = true;
  ElMessage.success("合同变更审批操作已提交");
  approvalSubmitting.value = false;
}
function jumpToContractChangeModule(id) {
  const container = contractChangeScrollArea.value;
  const target = container?.querySelector("#" + id);
  if (!target) return;
  currentContractChangeModule.value = id;
  container.scrollTo({ top: Math.max(0, target.offsetTop - 58), behavior: "smooth" });
}
function handleContractChangeRisk(targetId, message) {
  if (contractChangeModules.value.some((item) => item.id === targetId)) {
    jumpToContractChangeModule(targetId);
    return;
  }
  ElMessage.info(message);
}
function updateContractChangeCurrentModule() {
  const container = contractChangeScrollArea.value;
  if (!container) return;
  const threshold = container.getBoundingClientRect().top + 110;
  let active = contractChangeModules.value[0]?.id;
  for (const item of contractChangeModules.value) {
    const target = container.querySelector("#" + item.id);
    if (target && target.getBoundingClientRect().top <= threshold) active = item.id;
  }
  if (active) currentContractChangeModule.value = active;
}
function savePendingContract() {
  pendingContracts.value.push({
    budgetCode: contractDraft.budget.code,
    contractType: contractDraft.typeLabel,
    enterprise: contractDraft.enterprise || contractDraft.budget.supplier,
    responsible: contractDraft.responsible,
    created: "2026-08-23 11:10",
  });
  contractCreateVisible.value = false;
  ElMessage.success("合同已暂存，可从待提交合同继续填写");
}
function submitContract() {
  contractCreateVisible.value = false;
  ElMessage.success(`${contractDraft.typeLabel}已提交审批`);
}
function continueContract(row) {
  pendingContractVisible.value = false;
  openContractPage(
    "edit",
    row.contractType === "采购合同" ? "purchase" : "sale",
    {
      ...row,
      code: `草稿-${row.budgetCode.slice(-5)}`,
      typeLabel: row.contractType,
      status: "待提交",
    },
  );
}
function openOrderDraft(row, type) {
  loadHuaweiShop(row);
  const key = `order-create-${type}-${row.code}`;
  if (!tabs.value.some((x) => x.key === key))
    tabs.value.push({
      key,
      title: `新建${type === "purchase" ? "采购" : "销售"}订单`,
      closable: true,
      orderPageMode: "create",
      orderType: type,
      data: { budget: row },
    });
  activeTab.value = key;
  activeView.value = "contract";
  orderDraft.budget = row;
  orderDraft.type = type;
  orderDraft.typeLabel = type === "purchase" ? "采购订单" : "销售订单";
  orderDraft.entrySource = "budget";
  orderDraft.documentSource = "线下";
  orderDraft.creator = "当前用户";
  orderDraft.createdAt = "—";
  orderDraft.businessType = normalizeOrderBusinessType(row.type);
  if (type === "purchase") {
    orderDraft.creationMethod = "contract";
  } else {
    const availableMethods = saleCreationMethodRules[orderDraft.businessType] || [];
    orderDraft.creationMethod = availableMethods.some(([value]) => value === "budget_later")
      ? "budget_later"
      : availableMethods.some(([value]) => value === "order_first")
        ? "order_first"
        : availableMethods[0]?.[0] || "contract";
  }
  orderDraft.budgetCode = row.code;
  orderDraft.partyLabel = type === "purchase" ? "供应商" : "客户";
  orderDraft.partyName = row.supplier;
  orderDraft.ownerLabel = type === "purchase" ? "采购责任人" : "业务员";
  orderDraft.ownerName = row.owner;
  orderDraft.purchaseSalesman = row.owner;
  orderDraft.responsiblePerson = row.owner;
  orderDraft.entity = row.entity;
  orderDraft.contractCode =
    type === "purchase" ? "CGHT-202608-00192" : "XSHT-202608-00018";
  orderDraft.supplierOrderCodes = type === "purchase" ? ["PO-20260908001", "华为采购-成都-0908"] : [];
  orderDraft.salesDurationDays = 30;
  orderDraft.prepaymentAllocated = 0;
  orderDraft.rebateAmount = 0;
  confirmedOrderBusinessType.value = orderDraft.businessType;
  confirmedOrderCreationMethod.value = orderDraft.creationMethod;
  confirmedOrderPartyName.value = orderDraft.partyName;
  currentOrderModule.value = "order-basic";
  orderAttachmentsExpanded.value = false;
  orderGoodsExpanded.value = false;
  purchaseRelatedTab.value = type === "purchase" ? "payment" : "receipt";
  orderValidationTriggered.value = false;
  dirty.value = true;
}
function openManualOrder(type) {
  loadHuaweiShop();
  const source = {
    code: "",
    owner: "当前用户",
    supplier: type === "purchase" ? "请选择供应商" : "请选择客户",
    type: "产品导向分销",
    entity: "四川科瑞供应链管理有限公司",
  };
  const key = `order-manual-${type}-${Date.now()}`;
  tabs.value.push({
    key,
    title: `新建${type === "purchase" ? "采购" : "销售"}订单`,
    closable: true,
    orderPageMode: "create",
    orderType: type,
    data: { budget: source },
  });
  activeTab.value = key;
  activeView.value = type === "purchase" ? "purchaseOrders" : "saleOrders";
  Object.assign(orderDraft, {
    budget: source,
    type,
    typeLabel: type === "purchase" ? "采购订单" : "销售订单",
    orderCode: "",
    entrySource: "list",
    businessType: "产品导向分销",
    creationMethod: "contract",
    documentSource: "线下",
    creator: "当前用户",
    createdAt: "—",
    budgetCode: "",
    contractCode: "",
    partyLabel: type === "purchase" ? "供应商" : "客户",
    partyName: type === "purchase" ? "四川智联商贸有限公司" : "",
    ownerLabel: type === "purchase" ? "采购责任人" : "业务员",
    ownerName: type === "purchase" ? "当前用户" : "",
    entity: source.entity,
    salesman: "当前用户",
    purchaseOwner: "当前用户",
    purchaseSalesman: "当前用户",
    responsiblePerson: "当前用户",
    department: type === "purchase" ? "采购部" : "销售部",
    businessLine: "西南业务部",
    businessTags: ["重点业务"],
    billTime: 30,
    address: type === "sale" ? "四川省 / 成都市 / 高新区 / 天府大道" : "",
    contact: type === "sale" ? "王经理" : "",
    phone: type === "sale" ? "13800000000" : "",
    province: type === "sale" ? "四川省 / 成都市 / 高新区" : "",
    autoSettlement: true,
    autoPaymentDraft: true,
    autoReceiptNotice: true,
    prepaymentAllocated: 0,
    rebateAmount: 0,
    salesDurationDays: 30,
    contractSituation: "generated",
    supplierOrderCodes: type === "purchase" ? [] : [],
    orderType: "普通采购订单",
  });
  confirmedOrderBusinessType.value = orderDraft.businessType;
  confirmedOrderCreationMethod.value = orderDraft.creationMethod;
  confirmedOrderPartyName.value = orderDraft.partyName;
  currentOrderModule.value = "order-basic";
  orderAttachmentsExpanded.value = false;
  orderGoodsExpanded.value = false;
  orderValidationTriggered.value = false;
  dirty.value = true;
}
function normalizeOrderBusinessType(type) {
  return ({ FA囤货: "FA-囤货分销", FA以销定采: "FA-以销定采", 项目A: "A类", 项目B: "B类" })[type] || type || "产品导向分销";
}
function orderHasLinkedContext() {
  return !!(
    orderDraft.budgetCode ||
    orderDraft.contractCode ||
    orderDraft.remark
  );
}
async function handleOrderBusinessTypeChange() {
  const nextType = orderDraft.businessType;
  const previousType = confirmedOrderBusinessType.value;
  if (nextType !== previousType && orderHasLinkedContext()) {
    try {
      await ElMessageBox.confirm(
        "切换业务类型将清空已关联的预算、合同及不适用字段，是否继续？",
        "确认切换业务类型",
        { type: "warning", confirmButtonText: "继续切换", cancelButtonText: "取消" },
      );
    } catch {
      orderDraft.businessType = previousType;
      return;
    }
  }
  confirmedOrderBusinessType.value = nextType;
  const first = orderCreationMethodOptions.value[0];
  orderDraft.creationMethod = first?.value || "";
  confirmedOrderCreationMethod.value = orderDraft.creationMethod;
  orderDraft.contractCode = "";
  orderDraft.budgetCode = "";
  ElMessage.info("已根据业务类型更新创建方式和关联字段");
}
async function handleOrderCreationMethodChange() {
  const nextMethod = orderDraft.creationMethod;
  const previousMethod = confirmedOrderCreationMethod.value;
  if (nextMethod !== previousMethod && orderHasLinkedContext()) {
    try {
      await ElMessageBox.confirm(
        "切换创建订单方式将调整关联单据和合同信息，是否继续？",
        "确认切换创建方式",
        { type: "warning", confirmButtonText: "继续切换", cancelButtonText: "取消" },
      );
    } catch {
      orderDraft.creationMethod = previousMethod;
      return;
    }
  }
  confirmedOrderCreationMethod.value = nextMethod;
  if (!showOrderContract.value) orderDraft.contractCode = "";
  if (["budget_later", "budget_no_contract"].includes(orderDraft.creationMethod)) orderDraft.budgetCode ||= "YSGL-202608-02660";
  if (!["budget_later", "budget_no_contract", "contract"].includes(orderDraft.creationMethod)) orderDraft.budgetCode = "";
}
function handleOrderContextChange(source) {
  if (source === orderDraft.partyLabel && orderDraft.type === "sale") {
    const firstAddress = orderDraft.shippingAddressList[0];
    if (firstAddress) handleOrderAddressChange(orderAddressValue(firstAddress), false);
  }
  ElMessage.success(`已根据${source}刷新自动带出字段，具体取值沿用正式逻辑`);
}
function purchaseSupplierHasManualChanges() {
  const profile = purchaseSupplierProfiles[confirmedOrderPartyName.value];
  if (!profile) return false;
  return [
    "ownerName",
    "purchaseSalesman",
    "responsiblePerson",
    "department",
    "businessLine",
    "billTime",
  ].some((key) => String(orderDraft[key] ?? "") !== String(profile[key] ?? ""));
}
async function handleOrderPartyChange(nextName) {
  if (orderDraft.type !== "purchase") {
    confirmedOrderPartyName.value = nextName;
    handleOrderContextChange(orderDraft.partyLabel);
    return;
  }
  const previousName = confirmedOrderPartyName.value;
  if (!nextName || nextName === previousName) return;
  const shouldConfirm = purchaseSupplierHasManualChanges() || !!orderDraft.contractCode || !!orderDraft.budgetCode;
  if (shouldConfirm) {
    try {
      await ElMessageBox.confirm(
        "切换供应商将清空已关联单据和人工调整的责任人等信息，并按新供应商重新带出。商品明细和附件不会清空，是否继续？",
        "确认切换供应商",
        { type: "warning", confirmButtonText: "继续切换", cancelButtonText: "取消" },
      );
    } catch {
      orderDraft.partyName = previousName;
      return;
    }
  }
  Object.assign(orderDraft, {
    contractCode: "",
    budgetCode: "",
    ownerName: "",
    purchaseSalesman: "",
    responsiblePerson: "",
    department: "",
    businessLine: "",
    billTime: "",
    businessTags: [],
    supplierOrderCodes: [],
  });
  const profile = purchaseSupplierProfiles[nextName] || purchaseSupplierProfiles["四川智联商贸有限公司"];
  Object.assign(orderDraft, {
    ...profile,
    businessTags: [...profile.businessTags],
  });
  confirmedOrderPartyName.value = nextName;
  orderValidationTriggered.value = false;
  ElMessage.success("已按新供应商重新带出账期、责任人、组织信息和默认业务标签");
}
function orderAddressValue(item) {
  return `${item.provinceCityDistrict} / ${item.receiveAddress}`;
}
function handleOrderAddressChange(value, showMessage = true) {
  const selected = orderDraft.shippingAddressList.find(
    (item) => orderAddressValue(item) === value,
  );
  if (!selected) return;
  orderDraft.address = orderAddressValue(selected);
  orderDraft.contact = selected.contact;
  orderDraft.phone = selected.phone;
  orderDraft.province = selected.provinceCityDistrict;
  if (showMessage) ElMessage.success("已带出联系人、联系电话和省市区");
}
function setOrderDayValue(key, value) {
  const digits = String(value ?? "").replace(/\D/g, "").slice(0, 4);
  orderDraft[key] = digits === "" ? "" : Math.min(3650, Number(digits));
}
function addContractShippingAddress(target) {
  const rows = target === "order" ? orderDraft.shippingAddressList : contractDraft.shippingAddressList;
  const candidates = [
    { contact: "李经理", phone: "13900000001", provinceCityDistrict: "四川省 / 成都市 / 武侯区", receiveAddress: "科华北路88号" },
    { contact: "周主管", phone: "13600000002", provinceCityDistrict: "重庆市 / 重庆市 / 渝北区", receiveAddress: "金开大道1666号" },
  ];
  rows.push({ ...candidates[rows.length % candidates.length] });
  ElMessage.success("已从客户地址中添加1条收货地址");
}
function removeContractShippingAddress(target, index) {
  const rows = target === "order" ? orderDraft.shippingAddressList : contractDraft.shippingAddressList;
  if (rows.length <= 1) {
    ElMessage.warning("系统生成销售合同至少保留1条收货地址");
    return;
  }
  rows.splice(index, 1);
}
function selectPurchaseContractWarehouse() {
  contractDraft.address = "成都市高新区天府大道 · 成都中心仓";
  contractDraft.contact = "王经理";
  contractDraft.phone = "13800000000";
  ElMessage.success("已带入成都中心仓的收货信息");
}
function parseOrderMoney(value) {
  const amount = Number(String(value ?? 0).replace(/[^\d.-]/g, ""));
  return Number.isFinite(amount) ? amount : 0;
}
function openSupplierOrderCodes() {
  supplierOrderCodesDraft.value = orderDraft.supplierOrderCodes.join("\n");
  supplierOrderCodesVisible.value = true;
}
function startOrderDetailModification() {
  if (!orderDetailCanModify.value) return;
  orderDetailModificationSnapshot = {
    autoSettlement: orderDraft.autoSettlement,
    supplierOrderCodes: [...orderDraft.supplierOrderCodes],
  };
  orderDetailEditing.value = true;
}
function cancelOrderDetailModification() {
  if (orderDetailModificationSnapshot) Object.assign(orderDraft, orderDetailModificationSnapshot);
  orderDetailEditing.value = false;
}
function saveOrderDetailModification() {
  if (!canEditOrderStatement.value) return;
  const rows = orderDraft.type === "purchase" ? purchaseOrderRows.value : saleOrderRows.value;
  const row = rows.find(item => item.code === orderDraft.orderCode);
  if (row) Object.assign(row, {
    autoSettlement: orderDraft.autoSettlement ? "是" : "否",
    supplierOrderCodes: [...orderDraft.supplierOrderCodes],
  });
  orderDetailEditing.value = false;
  ElMessage.success("修改已保存在本次原型演示中");
}
function saveSupplierOrderCodes() {
  orderDraft.supplierOrderCodes = supplierOrderCodesDraft.value
    .split(/\r?\n/)
    .map((item) => item.trim())
    .filter(Boolean);
  supplierOrderCodesVisible.value = false;
  ElMessage.success(`已保存${orderDraft.supplierOrderCodes.length}条供应商订单号`);
}
function handleSupplierOrderCodeImport(file) {
  if (!file.raw) return;
  const reader = new FileReader();
  reader.onload = () => {
    const imported = String(reader.result || "").trim();
    supplierOrderCodesDraft.value = [supplierOrderCodesDraft.value.trim(), imported]
      .filter(Boolean)
      .join("\n");
    ElMessage.success("已导入文件内容，请确认后保存");
  };
  reader.onerror = () => ElMessage.error("文件读取失败，请重试");
  reader.readAsText(file.raw);
}
function openOrderDetail(row, type) {
  loadHuaweiShop(row);
  orderDetailEditing.value = false;
  const key = `order-detail-${type}-${row.code}`;
  if (!tabs.value.some((item) => item.key === key)) {
    tabs.value.push({
      key,
      title: `详情-${row.code.slice(-6)}`,
      closable: true,
      orderPageMode: "detail",
      orderType: type,
      data: { ...row },
    });
  }
  activeTab.value = key;
  activeView.value = type === "purchase" ? "purchaseOrders" : "saleOrders";
  const businessType = normalizeOrderBusinessType(row.businessType);
  Object.assign(orderDraft, {
    budget: { code: row.budgetCode, type: businessType, supplier: row.supplier || row.customer, entity: row.entity },
    type,
    typeLabel: type === "purchase" ? "采购订单" : "销售订单",
    orderCode: row.code,
    entrySource: row.contractCode && row.contractCode !== "-" ? "contract" : "list",
    businessType,
    creationMethod: row.contractCode && row.contractCode !== "-" ? "contract" : "no_contract",
    documentSource: row.documentSource || "线下",
    creator: row.creator || row.purchaseOwner || row.salesman || "—",
    createdAt: row.created || "—",
    budgetCode: row.budgetCode === "-" ? "" : row.budgetCode,
    contractCode: row.contractCode === "-" ? "" : row.contractCode,
    partyLabel: type === "purchase" ? "供应商" : "客户",
    partyName: row.supplier || row.customer,
    ownerLabel: type === "purchase" ? "采购责任人" : "业务员",
    ownerName: row.purchaseOwner || row.salesman,
    purchaseSalesman: row.purchaseSalesman || row.purchaseOwner || row.salesman || "—",
    responsiblePerson: row.saleOwner || row.salesman || "—",
    entity: row.entity || "四川科瑞供应链管理有限公司",
    businessLine: row.businessUnit || "西南业务部",
    billTime: row.billTime ?? 30,
    autoSettlement: row.autoSettlement === undefined ? true : ["是", 1, true].includes(row.autoSettlement),
    invoiceType: row.invoiceType || "专票",
    paymentMethod: row.paymentMethod || (Number(row.billTime) > 0 ? "账期结算" : "款到发货"),
    orderType: row.directDelivery === "是" ? "直发订单" : "普通采购订单",
    priceProtection: parseOrderMoney(row.priceProtection),
    discount: parseOrderMoney(row.discount),
    prepaymentAllocated: parseOrderMoney(row.prepaymentAllocated),
    rebateAmount: parseOrderMoney(row.rebateAmount),
    salesDurationDays: row.salesDurationDays || 30,
    supplierOrderCodes: type === "purchase" ? [...(row.supplierOrderCodes || ["PO-20260908001", "华为采购-成都-0908", "临时订单A/第一批"])] : [],
  });
  confirmedOrderBusinessType.value = orderDraft.businessType;
  confirmedOrderCreationMethod.value = orderDraft.creationMethod;
  currentOrderModule.value = "order-basic";
  orderAttachmentsExpanded.value = false;
  orderGoodsExpanded.value = false;
  purchaseRelatedTab.value = type === "purchase" ? "payment" : "receipt";
}
function openOrderApproval(row, type) {
  loadHuaweiShop(row);
  orderDetailEditing.value = false;
  resetApprovalOperationState();
  const source = {
    code: row.code,
    owner: row.applicant,
    supplier: row.enterprise || row.supplier,
    type: "产品导向分销",
    entity: "四川科瑞供应链管理有限公司",
  };
  const key = `order-audit-${row.code}`;
  if (!tabs.value.some((item) => item.key === key)) {
    tabs.value.push({
      key,
      title: `审批-${row.code.slice(-5)}`,
      closable: true,
      orderPageMode: "audit",
      orderType: type,
      data: { ...row, budget: source },
    });
  }
  activeTab.value = key;
  activeView.value = type === "purchase" ? "purchaseOrders" : "saleOrders";
  Object.assign(orderDraft, {
    budget: source,
    type,
    typeLabel: type === "purchase" ? "采购订单" : "销售订单",
    orderCode: row.code,
    entrySource: "contract",
    businessType: "产品导向分销",
    creationMethod: "contract",
    documentSource: row.documentSource || "线下",
    creator: row.creator || row.applicant || "—",
    createdAt: row.created || row.submittedAt || "—",
    budgetCode: "YSGL-202608-02660",
    contractCode: type === "purchase" ? "CGHT-202608-00192" : "XSHT-202608-00018",
    partyLabel: type === "purchase" ? "供应商" : "客户",
    partyName: row.enterprise || row.supplier,
    ownerLabel: type === "purchase" ? "采购责任人" : "业务员",
    ownerName: row.applicant,
    entity: source.entity,
    salesman: row.applicant,
    purchaseOwner: row.applicant,
    purchaseSalesman: row.applicant,
    responsiblePerson: row.saleOwner || row.applicant,
    department: row.department,
    supplierOrderCodes: type === "purchase" ? ["PO-20260908001", "华为采购-成都-0908"] : [],
    orderType: "普通采购订单",
    salesDurationDays: 30,
    prepaymentAllocated: 0,
    rebateAmount: 0,
  });
  purchaseRelatedTab.value = type === "purchase" ? "payment" : "receipt";
  currentOrderModule.value = "order-basic";
  orderAttachmentsExpanded.value = false;
  orderGoodsExpanded.value = false;
}
function saveOrderDraft() {
  dirty.value = false;
  ElMessage.success(`${orderDraft.typeLabel}已保存为草稿`);
}
function submitOrder() {
  const firstIncomplete = orderModules.value.find((item) => item.status === "待完善");
  if (firstIncomplete) {
    orderValidationTriggered.value = true;
    jumpToOrderModule(firstIncomplete.id);
    ElMessage.error(`请先完善“${firstIncomplete.label}”中的必填内容`);
    return;
  }
  orderValidationTriggered.value = false;
  dirty.value = false;
  ElMessage.success(`${orderDraft.typeLabel}已提交审批`);
}
function resetApprovalFilters() {
  Object.assign(approvalFilters, {
    businessType: "",
    department: "",
    dateRange: [],
    keyword: "",
  });
}
function approvalStatusType(status) {
  return { done: "success", active: "warning", waiting: "info" }[status];
}
function approvalStatusLabel(status) {
  return { done: "已完成", active: "进行中", waiting: "未开始" }[status];
}
function approvalResultType(result) {
  return {
    提交: "primary",
    审核通过: "success",
    自动通过: "success",
    审批中: "warning",
    已驳回: "danger",
    已退回: "warning",
    抄送: "info",
  }[result] || "info";
}
function approvalOpinionText(row) {
  if (row.opinion && row.opinion !== "-") return row.opinion;
  if (row.eventType === "cc") return "流程规则触发抄送";
  return "未填写意见";
}
function approvalProgressRowClass({ row }) {
  if (row.group) return "parallel-group-row";
  if (row.eventType === "cc") return "cc-event-row";
  if (row.parallelChild)
    return row.result === "审批中"
      ? "parallel-child-row current-approval-row"
      : "parallel-child-row";
  if (row.result === "审批中") return "current-approval-row";
  return "";
}
function sendApprovalDiscussionComment() {
  const content = approvalDiscussionComment.value.trim();
  if (!content) return;
  approvalComments.value.push({
    user: "当前用户",
    role: "当前审批人",
    time: "刚刚",
    content,
    reply: null,
  });
  approvalDiscussionComment.value = "";
  ElMessage.success("评论已发表，不影响审批结论");
}
function handleApprovalOpen(row) {
  resetApprovalOperationState();
  if (row.businessType === "分销产品预算") {
    openDocument(row.state === "pending" ? "audit" : "detail", row);
  } else if (row.businessType === "合同变更") {
    const contract = contractRows.value.find(
      (item) => item.code === row.sourceContractCode,
    ) || contractRows.value.find((item) => item.type === row.contractType);
    const change = contractRows.value.find(item => item.documentType === "change" && item.code === row.code);
    if (change) openContractManagementRow(change, row.state === "pending" ? "audit" : "detail");
    else openContractChangePage(row.state === "pending" ? "audit" : "detail", {
      ...contract, changeCode: row.code, changeSealStatus: row.changeSealStatus || "",
    });
  } else if (["采购合同", "销售合同"].includes(row.businessType)) {
    const type = row.businessType === "采购合同" ? "purchase" : "sale";
    const contract = contractRows.value.find((item) => item.code === row.code) || {
      code: row.code,
      type,
      typeLabel: row.businessType,
      contractMode: "generated",
      enterprise: row.enterprise,
      budgetCode: "YSGL-202608-02658",
      orderCode: "-",
      amount: "¥380,000.00",
      owner: row.applicant,
      status: row.state === "pending" ? "审批中" : "已生效",
      created: row.submittedAt,
    };
    openContractPage("detail", type, {
      ...contract,
      status: row.state === "pending" ? "审批中" : contract.status,
    });
  } else if (["采购订单", "销售订单"].includes(row.businessType)) {
    openOrderApproval(
      row,
      row.businessType === "采购订单" ? "purchase" : "sale",
    );
  }
}
function switchView(view) {
  activeView.value = view;
  activeTab.value = view;
  if (!tabs.value.some((x) => x.key === view))
    tabs.value.push({
      key: view,
      title:
        view === "approval"
          ? "我的审批"
          : view === "contract"
            ? "合同管理"
            : view === "saleOrders"
              ? "销售订单"
              : view === "purchaseOrders"
                ? "采购订单"
                : "分销产品预算",
      closable: view !== "list",
    });
}
function activateTab(key) {
  activeTab.value = key;
  const tab = tabs.value.find((x) => x.key === key);
  if (
    ["list", "approval", "contract", "saleOrders", "purchaseOrders"].includes(
      key,
    )
  )
    activeView.value = key;
  else if (tab?.supplierPage) activeView.value = "contract";
  else if (tab?.orderPageMode) {
    if (tab.orderPageMode === "detail") {
      openOrderDetail(tab.data, tab.orderType);
      return;
    }
    activeView.value =
      tab.orderType === "purchase" ? "purchaseOrders" : "saleOrders";
    orderDraft.budget = tab.data?.budget || budgets.value[1];
    orderDraft.type = tab.orderType;
    orderDraft.typeLabel =
      tab.orderType === "purchase" ? "采购订单" : "销售订单";
  } else if (tab?.contractChangePageMode) {
    activeView.value = "contract";
    nextTick(() => contractChangeScrollArea.value?.scrollTo({ top: 0 }));
  } else if (tab?.contractPageMode) {
    activeView.value = "contract";
    contractPageMode.value = tab.contractPageMode;
    if (tab.contractPageMode !== "detail") {
      prepareContractDraft(
        tab.data?.budget || budgets.value[1],
        tab.contractType,
      );
      contractDraft.contractCode = tab.data?.code || "";
    }
  } else {
    activeView.value = "list";
    mode.value = tab.mode;
    Object.assign(documentData, tab.data);
  }
}
function openBudgetByCode(code) {
  if (!code || code === "-" || code === "—") return;
  const budget = budgets.value.find((item) => item.code === code);
  if (!budget) {
    ElMessage.warning("未找到对应预算单");
    return;
  }
  activeView.value = "list";
  openDocument("detail", budget);
}
function openBudgetFromContract() {
  openBudgetByCode(contractDraft.budget?.code);
}
function openOrderBudgetDetail() {
  openBudgetByCode(orderDraft.budgetCode);
}
function openOrderContractDetail() {
  const contract = contractRows.value.find(
    (item) => item.code === orderDraft.contractCode,
  );
  if (!contract) {
    ElMessage.warning("未找到对应合同单据");
    return;
  }
  openContractPage("detail", contract.type, contract);
}
const partyDrawerVisible = ref(false);
const partyDrawerName = ref("");
const partyDrawerKind = ref("supplier");
const contractSupplierVisible = ref(false);
function openContractPartyDetail(name, type) {
  openSupplierDetail(name, type === "purchase" ? "supplier" : "customer");
}
function openSupplierDetail(name, kind = "supplier") {
  const label = kind === "customer" ? "客户" : "供应商";
  ElMessage.info(`点击${label}“${name || "未填写名称"}”后，详情跳转及权限校验沿用原系统逻辑`);
}
function openOwnerDetail(name) {
  ElMessage.info(`进入责任人“${name || "未填写"}”详情`);
}
function jumpToContractModule(id) {
  const container = contractScrollArea.value,
    target = container?.querySelector(`#${id}`);
  if (!target) return;
  currentContractModule.value = id;
  container.scrollTo({
    top: Math.max(0, container.scrollTop + target.getBoundingClientRect().top - container.getBoundingClientRect().top - 16),
    behavior: "smooth",
  });
}
function updateContractCurrentModule() {
  const container = contractScrollArea.value;
  if (!container) return;
  const threshold = container.getBoundingClientRect().top + 110;
  let active = contractModules.value[0]?.id;
  for (const item of contractModules.value) {
    const target = container.querySelector(`#${item.id}`);
    if (target && target.getBoundingClientRect().top <= threshold)
      active = item.id;
  }
  if (active) currentContractModule.value = active;
}
function jumpToContractDetailModule(index) {
  const container = contractDetailScrollArea.value,
    target = container?.querySelectorAll(".section-card")[index];
  if (!target) return;
  currentContractDetailModule.value = index;
  container.scrollTo({
    top: Math.max(0, container.scrollTop + target.getBoundingClientRect().top - container.getBoundingClientRect().top - 16),
    behavior: "smooth",
  });
}
function updateContractDetailCurrentModule() {
  const container = contractDetailScrollArea.value;
  if (!container) return;
  const threshold = container.getBoundingClientRect().top + 110;
  let active = 0;
  container.querySelectorAll(".section-card").forEach((target, index) => {
    if (target.getBoundingClientRect().top <= threshold) active = index;
  });
  currentContractDetailModule.value = active;
}
function jumpToOrderModule(id) {
  const container = orderScrollArea.value,
    target = container?.querySelector(`#${id}`);
  if (!target) return;
  currentOrderModule.value = id;
  container.scrollTo({
    top: Math.max(0, target.offsetTop - 58),
    behavior: "smooth",
  });
}
function updateOrderCurrentModule() {
  const container = orderScrollArea.value;
  if (!container) return;
  const threshold = container.getBoundingClientRect().top + 110;
  let active = orderModules.value[0]?.id;
  for (const item of orderModules.value) {
    const target = container.querySelector(`#${item.id}`);
    if (target && target.getBoundingClientRect().top <= threshold)
      active = item.id;
  }
  if (active) currentOrderModule.value = active;
}
function jumpToBudgetModule(id) {
  const container = scrollArea.value,
    target = container?.querySelector(`#${id}`);
  if (!target) return;
  activeSection.value = id;
  container.scrollTo({
    top: Math.max(0, target.offsetTop - 58),
    behavior: "smooth",
  });
}
function jumpFromFlowControl(id) {
  if (id === "attachments") attachmentsExpanded.value = true;
  nextTick(() => jumpToBudgetModule(id));
}
function updateBudgetCurrentModule() {
  const container = scrollArea.value;
  if (!container) return;
  const threshold = container.getBoundingClientRect().top + 110;
  let active = budgetModules.value[0]?.id;
  for (const item of budgetModules.value) {
    const target = container.querySelector(`#${item.id}`);
    if (target && target.getBoundingClientRect().top <= threshold)
      active = item.id;
  }
  if (active) activeSection.value = active;
}
function budgetModuleStatus(item) {
  if (mode.value === "detail") {
    const labels = {
      related: "3类",
      attachments: "1个",
      "change-records": `${documentData.version || 0}次`,
      "approval-info": "已通过",
    };
    return { label: labels[item.id] || "已完成", className: "done" };
  }
  if (mode.value === "audit") {
    const labels = {
      attachments: "1个",
      "approval-progress": "当前",
      "approval-comments": "2条",
    };
    return {
      label: labels[item.id] || "已核对",
      className: item.id === "approval-progress" ? "warning" : "done",
    };
  }
  if (item.id === "basic") return { label: "待完善", className: "warning" };
  if (item.id === "attachments") return { label: "未上传", className: "empty" };
  return { label: "已完成", className: "done" };
}
function openDocument(nextMode, row = budgets.value[0]) {
  budgetValidationTriggered.value = false;
  const code = nextMode === "create" ? "new" : row.code,
    key = `${nextMode}-${code}`,
    existing = tabs.value.find((x) => x.key === key),
    actionName = { audit: "审核", edit: "编辑", detail: "详情" }[nextMode];
  if (!existing)
    tabs.value.push({
      key,
      title:
        nextMode === "create" ? "新建预算" : `${actionName}-${code.slice(-5)}`,
      closable: true,
      mode: nextMode,
      data: { ...row },
    });
  activeTab.value = key;
  mode.value = nextMode;
  Object.assign(documentData, row);
  documentData.editType = row.editType ?? 3;
  form.type = nextMode === "create" ? "产品导向分销" : row.type;
  form.supplier = row.supplier || form.supplier;
  form.owner = row.owner || form.owner;
  form.entity = row.entity || form.entity;
  form.supplement = nextMode === "create" ? "" : (row.supplement || "");
  form.dynamic =
    nextMode === "create"
      ? {}
      : {
          businessUnit: "西南业务部",
          marketEnvironment: "价格稳定",
          profitBackfill: 0,
          faChannel: "核心渠道",
          capitalOccupied: false,
          stockDays: 45,
          sourceOrder: "XSDD-202608-00286",
          customer: "重庆恒信贸易有限公司",
          projectRebate: false,
          purchaseMatch: "一单一采",
          projectCode: "XM-2026-018",
          projectName: "企业终端设备采购",
          deliveryBatch: 1,
        };
  dirty.value = nextMode === "create";
  nextTick(() => scrollArea.value?.scrollTo({ top: 0 }));
}
function changeMode(nextMode) {
  mode.value = nextMode;
  const tab = tabs.value.find((x) => x.key === activeTab.value);
  if (tab) {
    tab.mode = nextMode;
    tab.title = `编辑-${documentData.code.slice(-5)}`;
  }
  dirty.value = true;
}
function requestClose(key) {
  const tab = tabs.value.find((x) => x.key === key);
  const editablePage =
    (tab?.mode && ["create", "edit"].includes(tab.mode)) ||
    (tab?.orderPageMode && ["create", "edit"].includes(tab.orderPageMode));
  if (dirty.value && editablePage) {
    closingKey.value = key;
    showCloseConfirm.value = true;
    return;
  }
  closeTab(key);
}
function closeTab(key) {
  tabs.value = tabs.value.filter((x) => x.key !== key);
  activeTab.value = activeView.value;
  dirty.value = false;
}
function confirmClose() {
  showCloseConfirm.value = false;
  closeTab(closingKey.value);
}
function saveThenClose() {
  ElMessage.success("草稿已保存");
  showCloseConfirm.value = false;
  closeTab(closingKey.value);
}
function saveDraft() {
  dirty.value = false;
  ElMessage.success("草稿已保存");
}
function submitDocument() {
  budgetValidationTriggered.value = true;
  if (budgetProfitDescriptionError.value) {
    jumpToBudgetModule("plan");
    ElMessage.warning(budgetProfitDescriptionError.value);
    return;
  }
  dirty.value = false;
  ElMessage.success("预算已提交审批");
  closeTab(activeTab.value);
}
function completeAudit() {
  if (auditDialog.value === "reject" && !approvalComment.value.trim())
    return ElMessage.warning("请输入驳回原因");
  const result = auditDialog.value;
  const code = documentData.code;
  const item = budgets.value.find((x) => x.code === code);
  if (item) item.status = result === "approve" ? "审批完成" : "草稿";
  const task = approvalItems.value.find((x) => x.code === code);
  if (task) {
    task.state = "done";
    task.statusLabel = result === "approve" ? "已通过" : "已驳回";
    task.currentNode = result === "approve" ? "审批完成" : "已退回申请人";
  }
  auditDialog.value = "";
  ElMessage.success(result === "reject" ? "已驳回申请" : "审批已完成");
  closeTab(activeTab.value);
  switchView("approval");
}
function submitApprovalOperation() {
  if (approvalSubmitting.value) return;
  if (
    ["reject", "return"].includes(approvalDecision.value) &&
    !approvalOperationRemark.value.trim()
  ) {
    return ElMessage.warning(
      approvalDecision.value === "return"
        ? "退回时请填写退回原因"
        : "驳回时请填写原因",
    );
  }
  const selectedReturnNodes = approvalReturnNodeRows.filter(
    (node) => node.selected,
  );
  if (approvalDecision.value === "return" && !selectedReturnNodes.length) {
    return ElMessage.warning("请至少选择一个退回节点");
  }

  approvalSubmitting.value = true;

  if (approvalDecision.value === "return") {
    const firstReturnNode = selectedReturnNodes[0].name;
    const code =
      mode.value === "audit"
        ? documentData.code
        : activeOrderPage.value?.data?.code || activeContractPage.value?.data?.code;
    const task = approvalItems.value.find((item) => item.code === code);
    if (task) {
      task.state = "pending";
      task.statusLabel = "已退回";
      task.currentNode = `已退回：${firstReturnNode}`;
    }
    if (activeContractPage.value) {
      activeContractPage.value.data.status =
        firstReturnNode === "提交审批" ? "待提交" : "审批中";
    }
    ElMessage.success(`已选择 ${selectedReturnNodes.length} 个退回节点`);
    closeTab(activeTab.value);
    switchView("approval");
    approvalDecision.value = "approve";
    approvalOperationRemark.value = "";
    approvalSubmitting.value = false;
    return;
  }

  if (mode.value === "audit") {
    approvalComment.value = approvalOperationRemark.value;
    auditDialog.value = approvalDecision.value;
    completeAudit();
  } else if (activeOrderPage.value?.orderPageMode === "audit") {
    const task = approvalItems.value.find(
      (item) => item.code === activeOrderPage.value.data?.code,
    );
    if (task) {
      task.state = "done";
      task.statusLabel =
        approvalDecision.value === "approve" ? "已通过" : "已驳回";
    }
    ElMessage.success(
      approvalDecision.value === "approve" ? "订单审批已通过" : "订单已驳回",
    );
    closeTab(activeTab.value);
    switchView("approval");
  } else if (activeContractPage.value) {
    activeContractPage.value.data.status =
      approvalDecision.value === "approve" ? "已生效" : "待提交";
    ElMessage.success(
      approvalDecision.value === "approve" ? "合同审批已通过" : "合同已驳回",
    );
    closeTab(activeTab.value);
    switchView("approval");
  }

  approvalDecision.value = "approve";
  approvalOperationRemark.value = "";
  approvalSubmitting.value = false;
}
function cancelApprovalReturn() {
  approvalDecision.value = "approve";
  approvalOperationRemark.value = "";
}
function resetApprovalOperationState() {
  approvalDecision.value = "approve";
  approvalOperationRemark.value = "";
  approvalReturnNodeRows.forEach((node) => {
    node.selected = false;
  });
}
function addGoods() {
  goods.value.push({
    spuName: "",
    skuCode: "",
    skuName: "",
    businessUnit: "",
    purchaseQuantity: 1,
    purchaseAmount: 0,
    salePrice: 0,
    saleCycle: 30,
    stock: 0,
    numberStockUsed: 0,
    inPriceStockUsed: 0,
    safeAmount: 0,
    priceProtectionDate: "",
    rewardAmount: 0,
    rewardDate: "",
  });
  dirty.value = true;
}
function removeGoods(index) {
  goods.value.splice(index, 1);
  dirty.value = true;
}
function isProductAdded(product) {
  return goods.value.some((item) => item.skuCode === product.skuCode);
}
function isProductSelectable(product) {
  return !isProductAdded(product);
}
function openProductDialog() {
  productSelection.value = [];
  Object.assign(productFilters, {
    keyword: "",
    businessUnit: "",
    inStockOnly: false,
  });
  productDialogVisible.value = true;
}
function confirmProductSelection() {
  const additions = selectableProductSelection.value.map((product) => ({
    spuName: product.spuName,
    skuCode: product.skuCode,
    skuName: product.skuName,
    businessUnit: product.businessUnit,
    purchaseQuantity: 1,
    purchaseAmount: product.purchaseAmount,
    salePrice: product.salePrice,
    saleCycle: product.saleCycle,
    stock: product.stock,
    numberStockUsed: 0,
    inPriceStockUsed: product.purchaseAmount,
    safeAmount: 0,
    priceProtectionDate: "",
    rewardAmount: 0,
    rewardDate: "",
  }));
  goods.value.push(...additions);
  productDialogVisible.value = false;
  dirty.value = true;
  ElMessage.success(`已添加 ${additions.length} 个商品`);
}
function handleBusinessTypeChange(type) {
  budgetValidationTriggered.value = false;
  form.dynamic = {};
  documentData.type = type;
  dirty.value = true;
}
function handleBudgetBusinessPathChange(value) {
  const type = value?.[1];
  if (type) handleBusinessTypeChange(type);
}
function sanitizeDayValue(value, min = 0, max = 3650) {
  const digits = String(value ?? "").replace(/\D/g, "").slice(0, 4);
  if (digits === "") return "";
  return Math.max(min, Math.min(max, Number(digits)));
}
function setBudgetDayValue(key, value, min = 0) {
  form[key] = sanitizeDayValue(value, min);
  dirty.value = true;
}
function setDynamicDayValue(key, value) {
  form.dynamic[key] = sanitizeDayValue(value, 0);
  dirty.value = true;
}
function setContractDayValue(key, value, min = 0, max = 3650) {
  contractDraft[key] = sanitizeDayValue(value, min, max);
}
function isDayField(key) {
  return /Days$/i.test(key);
}
function contractBudgetFieldValue(key) {
  return (
    {
      businessUnit: contractDraft.businessLine,
      marketEnvironment: "价格稳定",
      profitBackfill: "¥0.00",
      sourceOrder: "XSDD-202608-00286",
      customer: "重庆恒信贸易有限公司",
      projectRebate: "否",
      faChannel: "核心渠道",
      capitalOccupied: "否",
      stockDays: "45天",
      purchaseMatch: "一单一采",
      projectCode: "XM-2026-018",
      projectName: "企业终端设备采购",
      deliveryBatch: "1批",
    }[key] || "-"
  );
}
function handleBatchImport(file) {
  ElMessage.success(`已导入 ${file.name}，请核对商品明细`);
  dirty.value = true;
}
function handleAttachmentChange(file) {
  if ((file.raw?.size || file.size) / 1024 / 1024 > 20) {
    ElMessage.error("单个附件不能超过20MB");
    return;
  }
  dirty.value = true;
}
function handleOrderAttachmentChange(file) {
  const size = file.raw?.size || file.size || 0;
  if (size / 1024 / 1024 > 100) {
    ElMessage.error("单个附件不能超过100MB");
    return;
  }
  if (!orderAttachmentFiles.value.some((item) => item.uid === file.uid)) {
    orderAttachmentFiles.value.push({
      uid: file.uid || `order-attachment-${Date.now()}`,
      name: file.name,
      status: "success",
      sizeLabel:
        size >= 1024 * 1024
          ? `${(size / 1024 / 1024).toFixed(1)} MB`
          : `${Math.max(1, Math.round(size / 1024))} KB`,
    });
    orderAttachmentsExpanded.value = true;
  }
}
function removeOrderAttachmentFile(file) {
  orderAttachmentFiles.value = orderAttachmentFiles.value.filter(
    (item) => item.uid !== file.uid,
  );
}
function previewContractFile(row) {
  ElMessage.info(`打开 ${row.name}，可在文件预览中下载`);
}
function downloadElectronicSealFile() {
  ElMessage.success("电子用印合同文件已开始下载");
}
function requestContractSeal() {
  ElMessage.success("用印申请已提交");
}
async function copyActiveContractLink() {
  const code = activeContractPage.value?.data?.code || "contract";
  const link = `${window.location.origin}${window.location.pathname}#contract-${encodeURIComponent(code)}`;
  try {
    await navigator.clipboard.writeText(link);
    ElMessage.success("合同链接已复制");
  } catch {
    ElMessage.info(`合同链接：${link}`);
  }
}
function contractModeLabel(mode) {
  return (
    {
      generated: "系统生成合同",
      upload: "上传合同",
      framework: "适用框架协议",
    }[mode] || "系统生成合同"
  );
}
function contractSourceLabel(contract) {
  if (contract?.goodsSource === "salesOrder") return "销售订单生成";
  if (contract?.goodsSource === "budget" || contract?.budgetCode) return "预算单生成";
  return "—";
}
function contractDownstreamOrderCode(contract) {
  if (!contract || contract.goodsSource === "salesOrder") return "";
  return contract.orderCode && contract.orderCode !== "-"
    ? contract.orderCode
    : "";
}
async function generateContractFile() {
  const generatedCount = contractWorkingFiles.value.filter(
    (file) => file.source === "generated",
  ).length;
  if (generatedCount > 0) {
    try {
      await ElMessageBox.confirm(
        "重新生成后将保留当前合同文件，并新增一个合同版本。是否继续？",
        "重新生成合同",
        {
          type: "warning",
          confirmButtonText: "继续生成",
          cancelButtonText: "取消",
        },
      );
    } catch {
      return;
    }
  }
  const version = contractWorkingFiles.value.length + 1;
  const name =
    contractDraft.type === "purchase"
      ? `采购合同正文-系统生成-V${version}.docx`
      : `销售合同正文-系统生成-V${version}.docx`;
  contractWorkingFiles.value.push({
    source: "generated",
    name,
    version: `V${version}`,
    size: "2.6 MB",
    companyTemplate: "是",
    sealConfigured: false,
    sealCount: 0,
  });
  ElMessage.success(`合同V${version}已生成并加入文件列表`);
  nextTick(() => {
    document
      .getElementById("contract-files-section")
      ?.scrollIntoView({ behavior: "smooth", block: "start" });
  });
}
function generatePrototypeContractCode() {
  contractDraft.contractCode = `${contractDraft.type === "purchase" ? "CGHT" : "XSHT"}-202608-00208`;
  ElMessage.success("合同编号已生成");
}
async function handleContractFileUpload(file) {
  if (contractWorkingFiles.value.length > 0) {
    try {
      await ElMessageBox.confirm(
        "当前已有合同文件，本次上传将作为新的合同版本加入列表。是否继续？",
        "上传合同文件",
        {
          type: "warning",
          confirmButtonText: "作为新版本上传",
          cancelButtonText: "取消",
        },
      );
    } catch {
      return;
    }
  }
  const version = contractWorkingFiles.value.length + 1;
  contractWorkingFiles.value.push({
    source: "upload",
    name: file.name,
    version: `V${version}`,
    size: file.size ? `${(file.size / 1024 / 1024).toFixed(1)} MB` : "-",
    companyTemplate: "识别中",
    sealConfigured: false,
    sealCount: 0,
  });
  ElMessage.success(`合同V${version}已上传，正在进行AI识别`);
}
function handleContractOtherAttachmentUpload(file) {
  contractOtherFiles.value.push({
    uid: file.uid,
    name: file.name,
    size: file.size ? `${(file.size / 1024 / 1024).toFixed(1)} MB` : "-",
  });
  ElMessage.success("附件已上传");
}
function removeContractOtherFile(file) {
  const index = contractOtherFiles.value.indexOf(file);
  if (index >= 0) contractOtherFiles.value.splice(index, 1);
  ElMessage.success("附件已删除");
}
function handleOrderProofUpload(file) {
  orderProofFiles.value.push({
    name: file.name,
    size: file.size ? `${(file.size / 1024 / 1024).toFixed(1)} MB` : "-",
  });
}
function configureSeal(row) {
  row.sealConfigured = true;
  row.sealCount = row.sealCount || 1;
  ElMessage.success(`已打开 ${row.name} 的印章配置`);
}
function removeContractFile(row) {
  const list =
    contractDraft.contractMode === "framework"
      ? orderProofFiles.value
      : contractWorkingFiles.value;
  const index = list.indexOf(row);
  if (index >= 0) list.splice(index, 1);
  ElMessage.success("文件已删除");
}
function archiveTypeLabel(type) {
  return contractArchiveTypes.find((item) => item.value === type)?.label || "";
}
function loadArchiveRecord(type) {
  const label = archiveTypeLabel(type);
  const record = contractArchiveRows.value.find((item) =>
    item.type.startsWith(label),
  );
  Object.assign(contractArchiveForm, {
    type,
    status: record?.status || "待归档",
    operator:
      record?.operator === "-"
        ? contractArchiveTarget.value?.owner || "张晨"
        : record?.operator || contractArchiveTarget.value?.owner || "张晨",
    date: record?.date || "2026-08-25",
    attachment: record?.attachment || "",
    remark: record?.remark || "",
  });
}
async function openContractArchive(row) {
  try {
    await ElMessageBox.confirm(
      "归档后，合同将从日常处理列表中移出，但合同数据及关联单据仍可查询。",
      "归档合同",
      {
        type: "warning",
        confirmButtonText: "继续归档",
        cancelButtonText: "取消",
      },
    );
    contractArchiveTarget.value = row;
    loadArchiveRecord("contractScan");
    contractArchiveVisible.value = true;
  } catch {
    /* 用户取消 */
  }
}
function handleArchiveTypeChange(type) {
  loadArchiveRecord(type);
}
function handleArchiveFileChange(file) {
  contractArchiveForm.attachment = file.name;
}
function submitContractArchive() {
  const type = archiveTypeLabel(contractArchiveForm.type);
  const archiveRow = contractArchiveRows.value.find((item) =>
    item.type.startsWith(type),
  );
  if (archiveRow)
    Object.assign(archiveRow, {
      status: contractArchiveForm.status,
      operator: contractArchiveForm.operator,
      date: contractArchiveForm.date,
      attachment: contractArchiveForm.attachment,
      remark: contractArchiveForm.remark,
    });
  if (contractArchiveForm.status === "已归档")
    contractArchiveHistory.value[contractArchiveForm.type].unshift({
      time: `${contractArchiveForm.date} 14:30`,
      operator: contractArchiveForm.operator,
      attachment: contractArchiveForm.attachment || "-",
      remark: contractArchiveForm.remark || "-",
    });
  contractArchiveVisible.value = false;
  ElMessage.success(`${type}归档信息已保存，并形成一条历史记录`);
}
async function cancelContract(row) {
  try {
    await ElMessageBox.confirm(
      `合同作废后不可继续执行后续业务，确定作废合同 ${row.code} 吗？`,
      "合同作废",
      {
        type: "warning",
        confirmButtonText: "确认作废",
        cancelButtonText: "取消",
      },
    );
    row.status = "已作废";
    const source = contractRows.value.find((item) => item.code === row.code);
    if (source) source.status = "已作废";
    ElMessage.success("合同已作废");
  } catch {
    /* 用户取消 */
  }
}
watch(
  () => activeContractChangePage.value?.contractChangePageMode,
  (mode) => {
    contractChangeFullInfoExpanded.value = mode ? ["current"] : [];
  },
  { immediate: true },
);
watch(
  () => contractDraft.contractMode,
  (next, previous) => {
    if (!previous || next === previous) return;
    contractDraft.contractCode = "";
    if (next === "framework") {
      contractWorkingFiles.value = [];
      contractDraft.frameworkCode = "";
    } else {
      orderProofFiles.value = [];
      contractDraft.frameworkCode = "";
      contractWorkingFiles.value = [];
    }
    ElMessage.info(
      `已切换为${contractModeLabel(next)}，不适用的合同内容和文件已清空`,
    );
  },
  { flush: "sync" },
);

onMounted(() => {
  if (prototypeVariant === "flow-template") {
    openDocument("create");
    attachmentsExpanded.value = false;
  }
});
</script>

<style lang="scss" scoped>
.workspace {
  height: 100%;
  min-width: 1080px;
  display: flex;
  background: #eef1f5;
  color: #323a45;
}
.task-rail {
  width: 220px;
  flex: none;
  padding: 18px 12px;
  background: #fff;
  border-right: 1px solid #e5e9ef;
  .rail-title {
    padding: 0 12px 14px;
    font-size: 15px;
    font-weight: 700;
  }
  button {
    width: 100%;
    border: 0;
    background: transparent;
    border-radius: 5px;
    padding: 11px 12px;
    margin-bottom: 4px;
    color: #667685;
    display: flex;
    align-items: center;
    gap: 9px;
    cursor: pointer;
    font-size: 14px;
    text-align: left;
    svg {
      width: 17px;
    }
    b {
      margin-left: auto;
      min-width: 20px;
      padding: 2px 6px;
      border-radius: 10px;
      color: #fff;
      background: #f45454;
      font-size: 11px;
    }
    &.active {
      color: #1687f8;
      background: #eaf4ff;
      font-weight: 600;
    }
  }
  .rail-tip {
    margin: 22px 10px;
    padding: 12px;
    color: #8592a0;
    background: #f7f9fb;
    border-radius: 6px;
    font-size: 12px;
    line-height: 1.65;
  }
}
.stage {
  min-width: 0;
  flex: 1;
  height: 100%;
  display: flex;
  flex-direction: column;
}
.business-tabs {
  height: 42px;
  display: flex;
  align-items: end;
  gap: 5px;
  padding: 0 10px;
  background: #dfe4ea;
  button {
    height: 34px;
    min-width: 130px;
    padding: 0 12px;
    border: 0;
    border-radius: 5px 5px 0 0;
    background: #f4f6f8;
    color: #667685;
    cursor: pointer;
    display: flex;
    gap: 10px;
    justify-content: space-between;
    align-items: center;
    &.active {
      color: #1687f8;
      background: #fff;
    }
    .tab-close {
      width: 14px;
    }
  }
}
.approval-launch {
  align-self: center;
  margin-left: auto;
  margin-right: 4px;
  .approval-shortcut {
    min-width: 112px;
    width: 112px;
    height: 30px;
    padding: 0 12px;
    border: 1px solid #d7dee7;
    border-radius: 4px;
    background: #fff;
    color: #566472;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    white-space: nowrap;
    &:hover {
      border-color: #1687f8;
      color: #1687f8;
    }
    svg {
      width: 16px;
      flex: none;
    }
    span {
      white-space: nowrap;
    }
  }
  :deep(.el-badge__content) {
    top: 2px;
    right: 5px;
  }
}
.list-page,
.approval-center {
  margin: 10px;
  padding: 22px;
  background: #fff;
  min-height: 0;
  flex: 1;
  overflow: auto;
}
.page-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  h1 {
    margin: 0 0 5px;
    font-size: 20px;
  }
  p {
    margin: 0;
    color: #93a0ad;
    font-size: 13px;
  }
}
.prototype-list-scope-note {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: -8px 0 16px;
  padding: 8px 12px;
  border: 1px dashed #d9e0e7;
  border-radius: 4px;
  background: #f7f8fa;
  color: #7b8794;
  font-size: 12px;
  line-height: 20px;
}
.prototype-list-scope-note > svg {
  width: 15px;
  height: 15px;
  flex: none;
  color: #9aa5b1;
}
.prototype-list-scope-note b {
  color: #5e6b78;
  font-weight: 600;
}
.filters {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
  .el-input {
    width: 340px;
    margin-left: auto;
  }
}
.approval-item {
  min-height: 78px;
  display: flex;
  gap: 14px;
  align-items: center;
  padding: 14px 18px;
  border: 1px solid #e7eaf0;
  border-radius: 6px;
  margin-bottom: 10px;
  cursor: pointer;
  transition: 0.2s;
  &:hover {
    border-color: #79bbff;
    box-shadow: 0 3px 12px rgba(24, 144, 255, 0.09);
  }
  .approval-icon {
    width: 42px;
    height: 42px;
    display: grid;
    place-items: center;
    border-radius: 6px;
    color: #1687f8;
    background: #eaf4ff;
    svg {
      width: 21px;
    }
  }
  .approval-copy {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 7px;
    span {
      color: #8592a0;
      font-size: 12px;
    }
  }
  > svg {
    width: 15px;
    color: #a6afb8;
  }
}
.approval-filters {
  display: grid;
  grid-template-columns: 180px 170px 300px minmax(260px, 1fr);
  gap: 10px;
  padding: 12px;
  margin-bottom: 14px;
  border: 1px solid #e7eaf0;
  border-radius: 5px;
  background: #f7f9fb;
  .el-select,
  .el-input,
  .el-date-editor {
    width: 100%;
  }
}
.document-page {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
}
.document-header {
  min-height: 82px;
  flex: none;
  padding: 14px 24px;
  background: #fff;
  border-bottom: 1px solid #e6e9f2;
  display: flex;
  justify-content: space-between;
  align-items: center;
  .eyebrow {
    color: #1687f8;
    font-size: 12px;
    margin-bottom: 5px;
  }
  h1 {
    margin: 0;
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 20px;
  }
  p {
    margin: 5px 0 0;
    color: #8592a0;
    font-size: 12px;
  }
}
.budget-create-header-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
.document-layout {
  min-height: 0;
  flex: 1;
  display: flex;
}
.document-scroll {
  flex: 1;
  min-width: 0;
  padding: 16px 18px 50px;
  overflow: auto;
  scroll-behavior: smooth;
}
.approval-page-main {
  min-width: 0;
  min-height: 0;
  display: flex;
  flex: 1;
  flex-direction: column;
}
.approval-page-main > .document-scroll,
.approval-page-main > .order-document-scroll {
  min-height: 0;
  flex: 1;
}
.audit-summary {
  max-width: 1400px;
  margin: 0 auto 12px;
  padding: 12px 16px;
  border: 1px solid #b8e8dc;
  background: #f1fbf8;
  border-radius: 6px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  > div {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  svg {
    width: 18px;
    color: #13a884;
  }
  .risk {
    color: #b66a00;
    svg {
      color: #e99516;
    }
  }
}
.section-card {
  max-width: 1400px;
  margin: 0 auto 14px;
  padding: 20px 22px;
  background: #fff;
  border: 1px solid #e7eaf0;
  border-radius: 6px;
  scroll-margin-top: 16px;
}
.section-heading {
  display: flex;
  align-items: center;
  gap: 12px;
  padding-bottom: 16px;
  margin-bottom: 17px;
  border-bottom: 1px solid #edf0f3;
  .section-number {
    color: #1687f8;
    font: 700 18px/1 monospace;
  }
  h2 {
    margin: 0;
    font-size: 15px;
  }
  .section-extra {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 8px;
    :deep(.el-upload) {
      display: inline-flex;
    }
  }
}
.budget-create-page {
  background: #fff;
  .document-header {
    min-height: 56px;
    padding: 9px 18px;
  }
  .document-header .eyebrow {
    display: none;
  }
  .document-header h1 {
    font-size: 18px;
  }
  .document-scroll {
    padding: 8px 16px 24px;
    background: #fff;
  }
  .section-card {
    box-sizing: border-box;
    width: 100%;
    max-width: 1600px;
    margin-bottom: 8px;
    padding: 12px 16px;
    border-color: #cfe0f5;
    border-radius: 6px;
    box-shadow: none;
  }
  .section-heading {
    min-height: 28px;
    margin-bottom: 10px;
    padding-bottom: 8px;
    gap: 10px;
  }
  .section-heading .section-number {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    background: #1687f8;
    color: #fff;
    display: grid;
    place-items: center;
    font: 700 13px/1 sans-serif;
  }
  .section-heading h2 {
    font-size: 15px;
  }
  #plan .split-panel {
    grid-template-columns: minmax(440px, 2fr) minmax(620px, 3fr);
    gap: 16px;
  }
  #plan .plan-form,
  #plan .metrics {
    padding: 12px 14px;
    border: 1px solid #cfe0f5;
    border-radius: 5px;
  }
  #plan .metrics {
    padding-left: 14px;
  }
  #plan .plan-form > h3,
  #plan .metrics > h3 {
    color: #1678d2;
  }
  #goods {
    border-color: #f2d5ae;
  }
  #goods .section-number {
    background: #f39828;
  }
  #attachments {
    border-color: #ded2f5;
  }
  #attachments .section-number {
    background: #7759d6;
  }
  .attachment-layout {
    gap: 28px;
  }
  .bottom-actions {
    margin-top: 10px;
    padding: 10px;
    border: 0;
  }
  :deep(.el-form-item) {
    margin-bottom: 10px;
  }
  :deep(.el-form-item__label) {
    padding: 0 10px 0 0;
    line-height: 32px;
  }
  :deep(.el-input__wrapper),
  :deep(.el-select__wrapper),
  :deep(.el-input-number) {
    min-height: 32px;
  }
}
.budget-create-page #basic :deep(.el-form-item) {
  display: grid;
  grid-template-columns: 112px minmax(0, 1fr);
  align-items: start;
}
.budget-create-page #basic :deep(.el-form-item__content) {
  min-width: 0;
}
.budget-create-page #basic :deep(.el-col-8) {
  max-width: 25%;
  flex: 0 0 25%;
}
.budget-create-page #plan .plan-form :deep(.el-form-item) {
  display: block;
  align-items: start;
}
.budget-create-page #plan .plan-form :deep(.el-form-item__content) {
  min-width: 0;
}
.budget-create-page #plan .plan-form > h3,
.budget-readonly-page #plan .plan-form > h3,
.budget-create-page #plan .metrics > h3,
.budget-readonly-page #plan .metrics > h3 {
  margin-top: 2px;
}

/* 预算计划与收益测算的分隔线始终贯穿左右区域完整高度。 */
:is(.budget-create-page, .budget-readonly-page) #plan .split-panel,
.contract-edit-page .contract-budget-plan,
.contract-detail-page .contract-budget-plan,
.order-edit-page .contract-budget-plan,
.order-detail-page .contract-budget-plan,
.order-audit-page .contract-budget-plan {
  align-items: stretch;
}
:is(.budget-create-page, .budget-readonly-page) #plan .metrics,
.contract-edit-page .contract-budget-plan > .metrics,
.contract-detail-page .contract-budget-plan > .metrics,
.order-edit-page .contract-budget-plan > .metrics,
.order-detail-page .contract-budget-plan > .metrics,
.order-audit-page .contract-budget-plan > .metrics {
  box-sizing: border-box;
  align-self: stretch;
}
.budget-plan-attachment {
  margin-top: 0;
  padding-top: 2px;
}
.budget-plan-attachment-label {
  margin-bottom: 7px;
  color: #667685;
  font-size: 12px;
  line-height: 20px;
}
.budget-plan-attachment :deep(.el-upload) {
  width: auto;
}
.budget-plan-attachment :deep(.el-upload-dragger) {
  width: 100%;
  height: 64px;
  min-height: 64px;
  padding: 9px 16px 8px;
  border-color: #d9dfe8;
  border-radius: 4px;
  background: #fff;
}
.budget-plan-attachment .upload-action {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  min-height: 20px;
  color: #1687f8;
  svg {
    flex: none;
    width: 14px;
    height: 14px;
  }
}
.budget-plan-attachment .upload-help {
  margin-top: 3px;
  color: #8a97a5;
  font-size: 11px;
}
.budget-plan-attachment .budget-file-list {
  margin-top: 8px;
}
.inline-attachment-upload :deep(.el-upload) {
  display: inline-flex;
  width: auto;
}
.inline-upload-row {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  min-height: 28px;
}
.inline-upload-action {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: #1687f8;
  font-size: 13px;
  white-space: nowrap;
}
.inline-upload-action svg {
  width: 14px;
  height: 14px;
}
.inline-upload-help {
  color: #8796a7;
  font-size: 12px;
  white-space: nowrap;
}
.budget-plan-attachment-more {
  margin-top: 4px;
  svg {
    width: 13px;
    margin-left: 4px;
    transition: transform 0.2s ease;
    &.rotated { transform: rotate(180deg); }
  }
}
.entity-select-with-risk {
  position: relative;
  width: 100%;
  &.has-risk :deep(.el-select__wrapper) {
    padding-left: 31px;
    border-color: #f2b8b5;
  }
}
.entity-risk-icon {
  position: absolute;
  z-index: 2;
  top: 50%;
  left: 10px;
  width: 15px;
  height: 15px;
  margin-top: -8px;
  border-radius: 50%;
  background: #e83b3b;
  color: #fff;
  font-size: 11px;
  font-weight: 700;
  line-height: 15px;
  text-align: center;
  cursor: help;
}
.budget-create-page {
  min-width: 0;
  .document-header {
    min-height: 52px;
    padding: 8px 18px;
    border-bottom-color: #dfe6ef;
  }
  .document-scroll {
    padding: 8px 16px 18px;
  }
  .section-card {
    max-width: none;
    margin: 0 0 8px;
    padding: 10px 14px;
    border-width: 1px;
    border-radius: 6px;
  }
  .section-heading {
    min-height: 26px;
    margin-bottom: 8px;
    padding-bottom: 7px;
  }
  .section-heading .section-number {
    width: 22px;
    height: 22px;
    font-size: 12px;
  }
  .section-heading h2 {
    font-size: 14px;
  }
  #basic {
    padding-bottom: 6px;
  }
  #basic .type-fields {
    margin: 0;
    padding: 0;
  }
  #basic :deep(.el-row) {
    row-gap: 0;
  }
  #basic :deep(.el-col-8) {
    padding-right: 10px !important;
    padding-left: 10px !important;
  }
  #basic :deep(.el-form-item) {
    grid-template-columns: 104px minmax(0, 1fr);
    margin-bottom: 8px;
  }
  #basic :deep(.el-form-item__label) {
    font-size: 12px;
  }
  #plan .split-panel {
    grid-template-columns: minmax(390px, 45fr) minmax(480px, 55fr);
    gap: 14px;
    align-items: stretch;
  }
  #plan .plan-form,
  #plan .metrics {
    padding: 10px 12px;
  }
  #plan .plan-form > h3,
  #plan .metrics > h3 {
    margin-bottom: 9px;
    font-size: 13px;
  }
  #plan .plan-form :deep(.el-form-item) {
    grid-template-columns: 140px minmax(0, 1fr);
    margin-bottom: 7px;
  }
  #plan .plan-form :deep(.el-form-item__label) {
    font-size: 12px;
    white-space: nowrap;
  }
  #plan .metric-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 0 20px;
  }
  #plan .metric-grid > div {
    min-height: 38px;
    padding: 5px 0;
    border-bottom: 1px dashed #e8edf3;
    border-radius: 0;
    background: transparent;
    display: grid;
    grid-template-columns: minmax(100px, 1fr) auto;
    align-items: center;
  }
  #plan .metric-grid > div.warning {
    background: transparent;
  }
  #plan .metric-grid > div span {
    font-size: 12px;
  }
  #plan .metric-grid > div strong {
    font-size: 15px;
    text-align: right;
  }
  #goods {
    padding-right: 10px;
    padding-left: 10px;
  }
  #goods .section-heading {
    padding-right: 4px;
    padding-left: 4px;
  }
  #goods :deep(.el-table) {
    font-size: 12px;
  }
  #goods :deep(.el-table .el-table__cell) {
    padding-top: 5px;
    padding-bottom: 5px;
  }
  #goods :deep(.el-input__wrapper),
  #goods :deep(.el-input-number) {
    min-height: 30px;
  }
  #attachments .attachment-layout {
    grid-template-columns: minmax(320px, 0.9fr) minmax(500px, 1.8fr);
    gap: 30px;
  }
  #attachments :deep(.el-upload-dragger) {
    height: 100px;
    padding: 18px 14px;
  }
  #attachments :deep(.el-textarea__inner) {
    min-height: 100px !important;
  }
  .bottom-actions {
    margin: 4px 0 0;
    padding: 8px 0 2px;
  }
  :deep(.el-button) {
    min-height: 32px;
  }
}
.budget-create-page {
  #basic :deep(.el-form-item) {
    grid-template-columns: 132px minmax(0, 1fr);
    align-items: start;
    min-height: 40px;
    margin-bottom: 10px;
  }
  #basic :deep(.el-form-item__label) {
    box-sizing: border-box;
    min-height: 32px;
    padding: 7px 14px 0 0;
    line-height: 18px;
    white-space: normal;
    word-break: break-word;
  }
  #basic :deep(.el-input),
  #basic :deep(.el-select),
  #basic :deep(.el-input-number) {
    width: 100%;
    min-width: 0;
  }
  #basic :deep(.el-input__inner),
  #basic :deep(.el-select__selected-item) {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  #basic .field-tip {
    grid-column: 2;
    max-width: 100%;
    margin-top: 5px;
    line-height: 18px;
    white-space: normal;
  }
  #plan .split-panel {
    grid-template-columns: minmax(560px, 58fr) minmax(420px, 42fr);
  }
  #plan .plan-form :deep(.el-form-item) {
    grid-template-columns: 132px minmax(0, 1fr);
    min-height: 38px;
    margin-bottom: 9px;
  }
  #plan .plan-form :deep(.el-form-item__label) {
    padding: 7px 14px 0 0;
    line-height: 18px;
    white-space: normal;
  }
  #plan .plan-form :deep(.el-input),
  #plan .plan-form :deep(.el-select),
  #plan .plan-form :deep(.el-date-editor),
  #plan .plan-form :deep(.el-input-number) {
    width: 100%;
  }
  #plan .metric-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 0 18px;
  }
}
.budget-create-page {
  #basic :deep(.el-form-item) {
    display: block;
    min-height: 0;
    margin-bottom: 12px;
  }
  #basic :deep(.el-form-item__label) {
    display: block;
    min-height: 0;
    padding: 0 0 6px;
    line-height: 20px;
    white-space: normal;
  }
  #basic .field-tip {
    display: block;
    max-width: 100%;
    margin-top: 5px;
    overflow: hidden;
    color: #8795a5;
    line-height: 18px;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  #basic :deep(.el-row) {
    align-items: start;
  }
  #basic .type-fields {
    margin-top: 0;
  }
}
.budget-create-page {
  #plan .split-panel {
    grid-template-columns: minmax(620px, 65fr) minmax(330px, 35fr);
    gap: 22px;
    align-items: start;
  }
  #plan .plan-form,
  #plan .metrics {
    padding: 0;
    border: 0;
    border-radius: 0;
  }
  #plan .metrics {
    padding-left: 22px;
    border-left: 1px solid #e4eaf1;
  }
  #plan .plan-form :deep(.el-col-12) {
    max-width: 50%;
    flex: 0 0 50%;
  }
  #plan .plan-form :deep(.el-col-24) {
    max-width: 100%;
    flex: 0 0 100%;
  }
  #plan .plan-form :deep(.el-form-item) {
    display: block;
    min-height: 0;
    margin-bottom: 12px;
  }
  #plan .plan-form :deep(.el-form-item__label) {
    display: block;
    padding: 0 0 6px;
    line-height: 20px;
    white-space: normal;
  }
  #plan .metric-grid {
    grid-template-columns: 1fr;
    gap: 0;
  }
  #plan .metric-grid > div {
    grid-template-columns: minmax(130px, 1fr) auto;
    min-height: 42px;
    padding: 7px 0;
  }
  #plan .metric-grid > div strong {
    font-size: 16px;
  }
  .flow-module-control {
    width: 164px;
  }
}
.document-page {
  .document-header {
    min-height: 72px;
    padding: 12px 22px;
  }
  .document-header h1 {
    font-size: 19px;
  }
  .document-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 6px 0 !important;
    margin-top: 8px !important;
  }
  .document-meta span {
    position: relative;
    margin-right: 18px;
    padding-right: 18px;
    color: #6f7d8b;
  }
  .document-meta span:not(:last-child)::after {
    position: absolute;
    right: 0;
    color: #c9d0d8;
    content: "|";
  }
  .document-scroll {
    padding-top: 10px;
  }
  .section-card {
    margin-bottom: 8px;
    padding: 12px 16px;
    border: 1px solid #e1e7ed;
    border-radius: 5px;
    box-shadow: none;
  }
  .section-heading {
    min-height: 28px;
    margin-bottom: 10px;
    padding-bottom: 9px;
  }
  .section-heading .section-number {
    width: 24px;
    height: 24px;
    display: grid;
    place-items: center;
    border-radius: 50%;
    background: #1687f8;
    color: #fff;
    font: 700 13px/1 sans-serif;
  }
  .section-heading h2 {
    font-size: 15px;
  }
  :deep(.el-table) {
    font-size: 12px;
  }
  :deep(.el-table .el-table__cell) {
    padding-top: 6px;
    padding-bottom: 6px;
  }
  :deep(.el-table th.el-table__cell) {
    background: #f4f6f9;
    color: #526170;
  }
  .bottom-actions {
    border: 0;
    box-shadow: none;
  }
}
.budget-readonly-page,
.contract-detail-page {
  .section-card {
    padding-bottom: 13px;
  }
  :deep(.el-form-item) {
    display: grid;
    grid-template-columns: 128px minmax(0, 1fr);
    align-items: center;
    min-height: 34px;
    margin-bottom: 4px;
  }
  :deep(.el-form-item__label) {
    height: auto;
    padding: 0 12px 0 0;
    line-height: 20px;
    color: #657485;
    font-weight: 600;
  }
  :deep(.el-input__wrapper),
  :deep(.el-select__wrapper) {
    min-height: 30px;
    padding: 0;
    background: transparent !important;
    box-shadow: none !important;
  }
  :deep(.el-input.is-disabled .el-input__inner),
  :deep(.el-textarea.is-disabled .el-textarea__inner) {
    color: #303944;
    -webkit-text-fill-color: #303944;
  }
  :deep(.el-input__inner) {
    font-size: 13px;
  }
  :deep(.el-textarea__inner) {
    padding: 7px 9px;
    background: #fafbfd;
    box-shadow: 0 0 0 1px #edf0f3 inset;
  }
  .split-panel {
    gap: 24px;
  }
  .metrics {
    padding-left: 20px;
  }
  .metric-grid > div {
    min-height: 50px;
    padding: 9px 12px;
    background: #fafbfd;
  }
  .secondary-contract-info :deep(.el-collapse-item__header),
  .detail-budget-collapse :deep(.el-collapse-item__header) {
    min-height: 40px;
    background: #f7f9fb;
  }
}
.contract-detail-page {
  .contract-key-summary {
    margin-bottom: 8px;
    border-color: #e1e7ed;
    box-shadow: none;
  }
  .contract-key-summary > div {
    padding: 12px 16px;
  }
  .contract-key-summary strong {
    font-size: 18px;
  }
  .contract-content-subtitle {
    margin-top: 4px;
  }
  .contract-readonly-section :deep(.el-input__wrapper) {
    background: transparent;
    box-shadow: none;
  }
}
.budget-create-page,
.contract-edit-page {
  .section-card,
  .contract-block {
    box-shadow: none;
  }
  .section-heading .section-number,
  .contract-block h3 b {
    border-radius: 50%;
  }
  .bottom-actions {
    position: relative;
    z-index: 2;
  }
}
.contract-edit-page {
  .contract-block h3 b {
    width: 24px;
    height: 24px;
    display: grid;
    place-items: center;
    flex: none;
    background: #1687f8;
    color: #fff;
  }
  .contract-block h3 b::before {
    font-size: 12px;
    color: #fff;
  }
  .contract-block h3 {
    min-height: 28px;
    margin-bottom: 10px;
    padding-bottom: 9px;
  }
  .contract-block {
    margin-bottom: 8px;
    padding: 13px 16px 5px;
    border-color: #e1e7ed;
  }
  .contract-directory-bar {
    min-height: 44px;
  }
  .document-header {
    min-height: 64px;
  }
}
.document-page {
  font-size: 13px;
  line-height: 1.5;
}
.document-page :deep(.el-form-item__label) {
  font-size: 13px;
}
.document-page :deep(.el-input__inner),
.document-page :deep(.el-select__selected-item),
.document-page :deep(.el-textarea__inner) {
  font-size: 13px;
}
.document-page .section-heading > .section-number {
  width: 24px !important;
  height: 24px !important;
  display: grid !important;
  place-items: center !important;
  flex: none;
  border-radius: 50% !important;
  background: #1687f8 !important;
  color: #fff !important;
  font: 700 13px/1 sans-serif !important;
}
.document-page .section-heading {
  gap: 10px;
}
.document-page .section-heading h2 {
  font-size: 15px;
  line-height: 24px;
}
.document-page .section-card + .section-card {
  margin-top: 0;
}
.contract-detail-page,
.contract-edit-page {
  position: relative;
}
.contract-detail-page > .document-scroll,
.contract-edit-page > .document-scroll {
  box-sizing: border-box;
  margin-right: 172px;
}
.contract-side-directory {
  position: absolute;
  z-index: 9;
  top: 73px;
  right: 0;
  bottom: 0;
  width: 164px;
  box-sizing: border-box;
  padding: 10px 8px;
  border-left: 1px solid #dfe5ec;
  background: #fff;
  overflow: auto;
}
.contract-edit-page > .contract-side-directory {
  top: 65px;
}
.side-directory-title {
  min-height: 34px;
  display: flex;
  align-items: center;
  padding: 0 9px;
  margin-bottom: 5px;
  border-radius: 4px;
  background: #f3f6f9;
  color: #566575;
  font-size: 12px;
  font-weight: 600;
}
.contract-side-directory button {
  width: 100%;
  min-height: 40px;
  display: grid;
  grid-template-columns: 26px minmax(0, 1fr);
  align-items: center;
  padding: 0 8px;
  margin-top: 4px;
  border: 0;
  border-left: 3px solid transparent;
  background: transparent;
  color: #667685;
  text-align: left;
  cursor: pointer;
}
.contract-side-directory button span {
  font-size: 11px;
}
.contract-side-directory button b {
  overflow: hidden;
  font-size: 12px;
  font-weight: 500;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.contract-side-directory button:hover,
.contract-side-directory button.active {
  border-left-color: #1687f8;
  background: #edf6ff;
  color: #1687f8;
}
.contract-operation-bar {
  max-width: none;
  margin-right: 0;
  margin-left: 0;
  box-shadow: none;
}
.contract-operation-bar > span,
.contract-operation-bar > strong {
  color: #526170;
  font-size: 13px;
}
.flow-module-control {
  width: 164px;
}
.flow-module-control .flow-control-item {
  min-height: 40px;
}
.flow-module-control .flow-control-item b {
  font-size: 12px;
}
.budget-create-page .section-card,
.budget-readonly-page .section-card,
.contract-detail-page .section-card,
.contract-edit-page .contract-block {
  margin-bottom: 8px;
}
.budget-create-page :deep(.el-form-item),
.contract-edit-page :deep(.el-form-item) {
  margin-bottom: 12px;
}
.budget-create-page :deep(.el-form-item__label),
.contract-edit-page :deep(.el-form-item__label) {
  padding-bottom: 6px;
  line-height: 20px;
}
.goods-actions {
  display: flex;
  flex-flow: row nowrap;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
  :deep(.el-upload) {
    display: flex !important;
    width: auto !important;
  }
  :deep(.el-button) {
    margin: 0;
  }
}
.field-tip {
  width: 100%;
  display: flex;
  align-items: flex-start;
  gap: 5px;
  margin-top: 7px;
  color: #8b97a3;
  font-size: 12px;
  line-height: 1.5;
  svg {
    width: 14px;
    flex: none;
    margin-top: 2px;
    color: #1687f8;
  }
}
.type-fields {
  margin-top: 2px;
  padding-top: 4px;
}
.robot-order-trigger-tip {
  margin-top: 5px;
  color: #7d8b99;
  font-size: 12px;
  line-height: 18px;
}
.supplier-robot-panel {
  margin-top: 12px;
  padding: 14px 16px 2px;
  border: 1px solid #dce8f5;
  border-radius: 6px;
  background: #f8fbff;
}
.supplier-robot-panel__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 12px;
  padding-bottom: 10px;
  border-bottom: 1px solid #e5edf6;
  > div {
    display: flex;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 10px;
  }
  strong {
    color: #31465b;
    font-size: 14px;
  }
  span {
    color: #7d8b99;
    font-size: 12px;
  }
}
.split-panel {
  display: grid;
  grid-template-columns: minmax(460px, 1.15fr) minmax(390px, 0.85fr);
  gap: 22px;
  h3 {
    margin: 0 0 15px;
    font-size: 14px;
    small {
      margin-left: 8px;
      color: #9aa5af;
      font-weight: 400;
    }
  }
  .metrics {
    padding-left: 22px;
    border-left: 1px solid #edf0f3;
  }
}
.metric-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
  > div {
    min-height: 87px;
    padding: 13px;
    background: #f7f9fb;
    border-radius: 5px;
    display: flex;
    flex-direction: column;
    gap: 5px;
    span,
    small {
      color: #8995a1;
      font-size: 12px;
    }
    .metric-label {
      display: flex;
      align-items: center;
      gap: 5px;
      svg {
        width: 14px;
        color: #8b98a5;
        cursor: help;
      }
    }
    strong {
      color: #27313a;
      font-size: 19px;
    }
    &.warning {
      background: #fff8eb;
      strong,
      small {
        color: #c97800;
      }
    }
  }
}
:global(.metric-rule-tooltip) {
  max-width: 480px;
  line-height: 1.6;
}
.file-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border: 1px solid #e7eaf0;
  border-radius: 5px;
  > svg {
    width: 26px;
    color: #1687f8;
  }
  > div {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 4px;
    span {
      color: #9aa5af;
      font-size: 12px;
    }
  }
}
.comment-history {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
  padding: 14px;
  border: 1px solid #e7eaf0;
  border-radius: 5px;
  background: #fafbfd;
  .comment-avatar {
    width: 34px;
    height: 34px;
    flex: none;
    display: grid;
    place-items: center;
    border-radius: 50%;
    color: #1687f8;
    background: #e8f4ff;
    font-weight: 600;
  }
  > div:last-child {
    flex: 1;
    b {
      margin-right: 10px;
      font-size: 13px;
    }
    span {
      color: #9aa5af;
      font-size: 12px;
    }
    p {
      margin: 8px 0 0;
      color: #596775;
      font-size: 13px;
    }
  }
}
.current-task-card {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 16px 18px;
  border: 1px solid #f0cf91;
  border-radius: 6px;
  background: #fffaf0;
  .task-state-icon {
    width: 42px;
    height: 42px;
    display: grid;
    place-items: center;
    border-radius: 50%;
    color: #c97800;
    background: #fff0ce;
    svg {
      width: 21px;
    }
  }
  .task-main {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 4px;
    span,
    small {
      color: #87939e;
      font-size: 12px;
    }
    strong {
      font-size: 15px;
    }
  }
  .task-stat {
    width: 180px;
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 5px 10px;
    span {
      color: #87939e;
      font-size: 12px;
    }
    strong {
      color: #c97800;
    }
    .el-progress {
      grid-column: 1 / 3;
    }
  }
}
.flat-approval-list {
  margin-top: 14px;
  border: 1px solid #e3e7ec;
  border-radius: 6px;
  overflow: hidden;
}
.flat-node {
  min-height: 66px;
  padding: 11px 15px;
  display: flex;
  align-items: center;
  gap: 13px;
  border-bottom: 1px solid #edf0f3;
  &:last-child {
    border-bottom: 0;
  }
  &.active {
    background: #fff9ed;
    box-shadow: inset 3px 0 #e99516;
  }
  &.waiting {
    background: #fafbfd;
  }
  .flat-order {
    width: 28px;
    height: 28px;
    flex: none;
    display: grid;
    place-items: center;
    border-radius: 50%;
    color: #8995a1;
    background: #edf0f3;
    font-size: 11px;
    svg {
      width: 20px;
      color: #13a884;
    }
  }
  &.active .flat-order {
    color: #e99516;
    background: #fff0ce;
    svg {
      color: #e99516;
    }
  }
  .flat-node-main {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 5px;
    strong {
      font-size: 13px;
    }
    span {
      color: #87939e;
      font-size: 12px;
    }
  }
  .flat-node-result {
    display: flex;
    align-items: center;
    gap: 12px;
    small {
      color: #98a3ad;
    }
  }
}
.flow-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 16px 0 10px;
  .flow-legend {
    display: flex;
    gap: 16px;
    color: #87939e;
    font-size: 12px;
    span {
      display: flex;
      align-items: center;
      gap: 5px;
    }
    i {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #c5ccd3;
      &.done {
        background: #13a884;
      }
      &.active {
        background: #e99516;
      }
    }
  }
}
.approval-flow {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.flow-group {
  border: 1px solid #e3e7ec;
  border-radius: 6px;
  overflow: hidden;
  &.active {
    border-color: #f0cf91;
  }
  .group-header {
    width: 100%;
    min-height: 64px;
    padding: 11px 15px;
    border: 0;
    background: #fafbfd;
    display: flex;
    align-items: center;
    gap: 12px;
    text-align: left;
    cursor: pointer;
    .group-no {
      width: 32px;
      color: #98a3ad;
      font: 700 13px monospace;
    }
    > div {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 4px;
      strong {
        font-size: 14px;
      }
      small {
        color: #939ea8;
      }
    }
    > svg {
      width: 15px;
      color: #8995a1;
      transition: transform 0.2s;
      &.collapsed {
        transform: rotate(-90deg);
      }
    }
  }
  .group-body {
    padding: 13px 15px 15px;
    border-top: 1px solid #edf0f3;
  }
}
.parallel-tip {
  display: flex;
  align-items: center;
  gap: 7px;
  margin-bottom: 12px;
  padding: 9px 12px;
  color: #90620c;
  background: #fff8e9;
  border-radius: 4px;
  font-size: 12px;
  svg {
    width: 16px;
  }
}
.branch-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
  &.parallel {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
.flow-branch {
  border: 1px solid #e4e8ed;
  border-radius: 5px;
  overflow: hidden;
  &.active {
    border-color: #e9b95d;
  }
  .branch-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 9px 11px;
    background: #f7f9fb;
    color: #596775;
    font-size: 12px;
    font-weight: 600;
  }
}
.flow-node {
  min-height: 66px;
  padding: 10px 11px;
  display: flex;
  align-items: center;
  gap: 9px;
  border-top: 1px solid #edf0f3;
  .node-marker {
    width: 22px;
    height: 22px;
    flex: none;
    svg {
      width: 20px;
      color: #13a884;
    }
    span {
      display: block;
      width: 12px;
      height: 12px;
      margin: 4px;
      border: 2px solid #c7ced5;
      border-radius: 50%;
    }
  }
  &.active .node-marker svg {
    color: #e99516;
  }
  .node-info {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 3px;
    b {
      font-size: 12px;
    }
    span,
    small {
      color: #8e99a4;
      font-size: 11px;
    }
  }
}
.record-toolbar {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 12px;
}
.approval-timeline {
  margin: 0 0 18px 15px;
  border-left: 1px solid #dfe4e9;
}
.timeline-item {
  position: relative;
  display: flex;
  gap: 11px;
  padding: 0 0 18px 18px;
  .timeline-dot {
    position: absolute;
    top: 12px;
    left: -5px;
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background: #1687f8;
    box-shadow: 0 0 0 4px #e8f4ff;
  }
  .comment-avatar {
    width: 34px;
    height: 34px;
    flex: none;
    display: grid;
    place-items: center;
    border-radius: 50%;
    color: #1687f8;
    background: #e8f4ff;
    font-weight: 600;
  }
  .timeline-content {
    flex: 1;
    > div {
      display: flex;
      align-items: center;
      gap: 8px;
      b {
        font-size: 13px;
      }
      span {
        margin-left: auto;
        color: #9aa5af;
        font-size: 12px;
      }
    }
    p {
      margin: 7px 0 0;
      color: #596775;
      font-size: 13px;
    }
  }
  &.system .timeline-dot {
    background: #99a4ae;
    box-shadow: 0 0 0 4px #edf0f3;
  }
}
.comment-title {
  margin: 0 0 9px;
  font-size: 13px;
  font-weight: 600;
}
.attachment-layout {
  display: grid;
  grid-template-columns: minmax(360px, 0.85fr) minmax(480px, 1.75fr);
  gap: 32px;
  h3 {
    margin: 0 0 12px;
    font-size: 13px;
    font-weight: 600;
  }
  :deep(.el-upload-dragger) {
    height: 132px;
    padding: 29px 16px;
    background: #fff;
  }
  .upload-action {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 7px;
    color: #1687f8;
    svg {
      width: 18px;
    }
  }
  .upload-help {
    margin-top: 15px;
    color: #98a3ad;
    font-size: 12px;
  }
  :deep(.el-textarea__inner) {
    min-height: 132px !important;
  }
}
.budget-basic-support {
  grid-template-columns: minmax(360px, 1fr) minmax(460px, 1.4fr);
  margin-top: 0;
  padding: 0 2px 2px;
}
.budget-basic-support .budget-file-list {
  margin-top: 8px;
}
.budget-basic-support :deep(.el-textarea__inner) {
  min-height: 88px !important;
}
.budget-supplement-result {
  min-height: 72px;
  padding: 9px 11px;
  border-left: 2px solid #dce8f4;
  white-space: pre-wrap;
}
@media (max-width: 1180px) {
  .budget-basic-support {
    grid-template-columns: 1fr;
    gap: 18px;
  }
}
.bottom-actions {
  max-width: 1400px;
  margin: 2px auto 0;
  padding: 18px 22px;
  background: #fff;
  border: 1px solid #e7eaf0;
  border-radius: 6px;
  display: flex;
  justify-content: center;
  gap: 8px;
}
.ai-recognition-panel {
  padding: 14px;
  border: 1px solid #d8e9fb;
  border-radius: 6px;
  background: #f7fbff;
  .ai-recognition-title {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 12px;
  }
}
.ai-recognition-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 10px;
  margin-bottom: 12px;
  > div {
    display: flex;
    flex-direction: column;
    gap: 5px;
    padding: 10px 12px;
    border-radius: 4px;
    background: #fff;
    span {
      color: #8b97a3;
      font-size: 12px;
    }
    b {
      color: #3d4852;
      font-size: 13px;
    }
  }
}
.dialog-comment {
  margin-top: 16px;
}
.product-dialog-toolbar {
  display: grid;
  grid-template-columns: minmax(320px, 1fr) 190px 130px;
  gap: 10px;
  align-items: center;
  margin-bottom: 12px;
  .el-input,
  .el-select {
    width: 100%;
  }
}
.reuse-original-dialog-note {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 56px;
  padding: 12px 14px;
  border-radius: 4px;
  background: #f5f8fb;
  color: #667685;
  font-size: 13px;
  svg { width: 16px; color: #1687f8; }
}
.product-selection-summary {
  display: flex;
  align-items: center;
  gap: 4px;
  margin-top: 12px;
  color: #667685;
  font-size: 13px;
  b {
    color: #1687f8;
  }
  span {
    margin-left: auto;
    color: #98a3ad;
    font-size: 12px;
  }
}
.record-budget-code {
  margin-bottom: 12px;
  color: #667685;
  font-size: 13px;
}
.precondition-list {
  display: flex;
  flex-direction: column;
  gap: 0;
  margin-top: 14px;
  border: 1px solid #e7eaf0;
  border-radius: 5px;
  > div {
    display: flex;
    align-items: center;
    gap: 9px;
    padding: 11px 13px;
    border-bottom: 1px solid #edf0f3;
    &:last-child {
      border-bottom: 0;
    }
    svg {
      width: 18px;
      &.passed {
        color: #13a884;
      }
      &.failed {
        color: #e99516;
      }
    }
    span {
      flex: 1;
    }
    b {
      color: #87939e;
      font-size: 12px;
    }
  }
}
:global(.contract-prototype-dialog .el-dialog__body) {
  max-height: calc(94vh - 132px);
  padding: 12px 14px;
  overflow: auto;
  background: #f3f5f7;
}
:global(.contract-prototype-dialog .el-dialog__footer) {
  padding: 12px 18px;
  border-top: 1px solid #e7eaf0;
}
.contract-prototype-content {
  display: flex;
  flex-direction: column;
  gap: 10px;
  counter-reset: contract-section;
}
.document-page :deep(.section-heading) {
  gap: 10px;
  min-height: 28px;
  margin-bottom: 10px;
  padding-bottom: 9px;
}
.document-page :deep(.section-heading > .section-number) {
  width: 24px !important;
  height: 24px !important;
  display: grid !important;
  place-items: center !important;
  flex: none !important;
  border-radius: 50% !important;
  background: #1687f8 !important;
  color: #fff !important;
  font: 700 13px/1 sans-serif !important;
}
.document-page :deep(.section-heading > h2) {
  font-size: 15px;
  line-height: 24px;
}
.budget-readonly-page,
.contract-detail-page {
  article :deep(.el-form-item) {
    display: block;
    min-height: 0;
    margin-bottom: 12px;
  }
  article :deep(.el-form-item__label) {
    display: block;
    min-height: 0;
    padding: 0 0 6px;
    line-height: 20px;
    color: #5f6f80;
    font-size: 13px;
    font-weight: 400;
  }
  article :deep(.el-input__wrapper),
  article :deep(.el-select__wrapper) {
    min-height: 32px;
    padding: 1px 11px;
    background: #f5f7fa !important;
    box-shadow: 0 0 0 1px #e2e7ed inset !important;
  }
  article :deep(.el-input.is-disabled .el-input__inner) {
    color: #596775;
    -webkit-text-fill-color: #596775;
  }
  article :deep(.el-textarea.is-disabled .el-textarea__inner) {
    background: #f5f7fa;
    color: #596775;
    -webkit-text-fill-color: #596775;
    box-shadow: 0 0 0 1px #e2e7ed inset;
  }
  .readonly-link-field {
    min-height: 32px;
    box-sizing: border-box;
    padding: 5px 11px;
    border: 1px solid #e2e7ed;
    border-radius: 4px;
    background: #f5f7fa;
  }
}
.contract-edit-page {
  position: fixed;
  z-index: 900;
  top: 64px;
  right: 0;
  bottom: 0;
  left: 220px;
  background: #eef1f5;
  .document-header {
    box-sizing: border-box;
    width: calc(100% - 18px);
    max-width: none;
    min-height: 82px;
    margin: 0 9px;
    padding: 13px 20px;
    border: 1px solid #e7eaf0;
    border-top: 0;
    border-radius: 0 0 6px 6px;
  }
  .document-scroll {
    padding-top: 10px;
  }
  .contract-block,
  .contract-directory-bar,
  .edit-scope-panel,
  .bottom-actions {
    max-width: none;
    margin-right: 10px;
    margin-left: 10px;
  }
}
.contract-detail-page {
  .section-card,
  .contract-key-summary,
  .approval-focus-panel,
  .module-directory-bar {
    max-width: none;
  }
  .document-scroll {
    padding-right: 12px;
    padding-left: 12px;
  }
}
.edit-scope-panel,
.approval-focus-panel {
  max-width: 1400px;
  box-sizing: border-box;
  margin: 0 auto 10px;
  padding: 10px 14px;
  display: flex;
  align-items: center;
  gap: 18px;
  border: 1px solid #d9e8f7;
  border-left: 4px solid #1687f8;
  border-radius: 5px;
  background: #f5faff;
  color: #667685;
  font-size: 12px;
}
.edit-scope-panel strong,
.approval-focus-panel strong {
  color: #303b47;
  font-size: 13px;
}
.edit-scope-panel span,
.approval-focus-panel span {
  padding-left: 14px;
  border-left: 1px solid #d8e2ec;
}
.approval-focus-panel {
  border-color: #f1d8a9;
  border-left-color: #e99516;
  background: #fffaf0;
}
.budget-key-summary {
  max-width: 1400px;
  box-sizing: border-box;
  margin: 0 auto 10px;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  border: 1px solid #e2e8ef;
  border-radius: 6px;
  background: #fff;
}
.budget-key-summary > div {
  padding: 14px 18px;
  border-right: 1px solid #e8edf3;
}
.budget-key-summary > div:last-child {
  border-right: 0;
}
.budget-key-summary span,
.budget-key-summary strong {
  display: block;
}
.budget-key-summary span {
  margin-bottom: 7px;
  color: #83909e;
  font-size: 12px;
}
.budget-key-summary strong {
  font-size: 20px;
}
.approval-bottom-actions {
  margin-top: 10px;
}
.contract-edit-scope {
  margin-top: 0;
}
.contract-key-summary {
  box-sizing: border-box;
  width: 100%;
  max-width: 1400px;
  margin: 0 auto 10px;
  padding: 13px 18px;
  border: 1px solid #e2e7ed;
  border-radius: 6px;
  background: #fff;
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 0;
  > div {
    min-width: 0;
    padding: 0 18px;
    border-right: 1px solid #edf0f3;
    display: flex;
    flex-direction: column;
    gap: 5px;
    &:first-child {
      padding-left: 0;
    }
    &:last-child {
      border-right: 0;
    }
  }
  span {
    color: #8995a1;
    font-size: 11px;
  }
  strong {
    overflow: hidden;
    color: #323a45;
    font-size: 15px;
    font-weight: 600;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .attention-value {
    color: #d27d0c;
  }
}
.contract-finance-summary {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
.contract-detail-page .document-header .eyebrow {
  display: flex;
  align-items: center;
  gap: 6px;
  span {
    padding: 2px 7px;
    border-radius: 3px;
    background: #edf5fd;
  }
}
.contract-detail-page {
  .document-scroll {
    padding: 12px 18px 42px;
  }
  .section-card {
    margin-bottom: 10px;
    padding: 15px 18px;
  }
  .section-heading {
    margin-bottom: 12px;
    padding-bottom: 11px;
  }
  :deep(.el-descriptions__cell) {
    padding: 8px 11px !important;
  }
  :deep(.el-table .el-table__cell) {
    padding-top: 7px;
    padding-bottom: 7px;
  }
}
.contract-approval-view {
  .approval-summary-view {
    border-color: #f0d6a4;
  }
  .contract-detail-info,
  .section-card:nth-of-type(4) {
    border-color: #f0d6a4;
  }
}
.contract-readonly-section {
  :deep(.el-form-item) {
    margin-bottom: 12px;
  }
  :deep(.el-input__wrapper) {
    background: #f5f7fa;
    box-shadow: 0 0 0 1px #e4e7ed inset;
  }
}
.detail-related-summary {
  display: flex;
  align-items: center;
  gap: 26px;
  padding: 11px 12px;
  color: #667685;
  font-size: 12px;
}
.detail-budget-collapse :deep(.el-collapse-item__content) {
  padding: 16px 4px 10px;
}
.detail-budget-collapse .source-budget-attachments {
  margin-top: 0;
}
.contract-readonly-section > .contract-content-subtitle {
  min-height: 46px;
  margin: 0 0 16px;
  padding: 0 16px;
  border: 1px solid #edf0f3;
  border-radius: 4px;
  background: #f8fafc;
  display: flex;
  align-items: center;
  color: #323a45;
  font-size: 15px;
  font-weight: 600;
}
.contract-readonly-section > .detail-file-subtitle {
  margin-top: 16px;
}
.detail-file-subtitle {
  margin-top: 16px;
}
.contract-attention-summary {
  box-sizing: border-box;
  width: 100%;
  max-width: 1400px;
  min-height: 44px;
  margin: 0 auto 10px;
  padding: 10px 14px;
  border: 1px solid #f1d7a6;
  border-radius: 6px;
  background: #fffaf0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  > div {
    display: flex;
    align-items: center;
    gap: 9px;
  }
  svg {
    width: 17px;
    color: #d98a13;
  }
  strong {
    color: #9a650d;
    font-size: 13px;
  }
  span {
    color: #7f8c98;
    font-size: 12px;
  }
}
.contract-directory-bar {
  position: sticky;
  z-index: 8;
  top: -14px;
  box-sizing: border-box;
  width: 100%;
  max-width: 1400px;
  min-height: 48px;
  margin: 0 auto 10px;
  padding: 8px 14px;
  border: 1px solid #dfe5ec;
  border-radius: 0 0 6px 6px;
  background: #fff;
  box-shadow: 0 3px 10px rgba(40, 55, 72, 0.08);
  display: flex;
  align-items: center;
  justify-content: space-between;
  :deep(.el-button svg) {
    width: 13px;
    margin-left: 7px;
  }
}
.module-directory-bar {
  position: sticky;
  z-index: 8;
  top: -14px;
  box-sizing: border-box;
  width: 100%;
  max-width: 1400px;
  min-height: 46px;
  margin: 0 auto 10px;
  padding: 7px 14px;
  border: 1px solid #dfe5ec;
  border-radius: 0 0 6px 6px;
  background: #fff;
  box-shadow: 0 3px 10px rgba(40, 55, 72, 0.08);
  display: flex;
  align-items: center;
  justify-content: space-between;
  :deep(.el-button svg) {
    width: 13px;
    margin-left: 7px;
  }
}
.budget-flow-template {
  .document-scroll {
    padding-right: 10px;
  }
  .auxiliary-module-control {
    min-height: 56px;
    padding: 0 14px;
    border: 1px solid #e2e7ed;
    border-radius: 5px;
    background: #f8fafc;
    display: flex;
    align-items: center;
    justify-content: space-between;
    > div {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    b {
      color: #344150;
      font-size: 13px;
    }
    span {
      color: #8a97a5;
      font-size: 12px;
    }
    svg {
      width: 14px;
      margin-left: 5px;
      transition: transform 0.2s;
    }
    svg.rotated {
      transform: rotate(180deg);
    }
    .attachment-layout {
      margin-top: 10px;
    }
  }
}
.flow-module-control {
  width: 172px;
  flex: none;
  padding: 10px 8px;
  border-left: 1px solid #dfe5ec;
  background: #fff;
  transition: width 0.2s;
  &.collapsed {
    width: 48px;
    padding: 10px 5px;
  }
  button {
    border: 0;
    cursor: pointer;
  }
  .flow-control-toggle {
    width: 100%;
    min-height: 34px;
    padding: 0 8px;
    border-radius: 4px;
    background: #f3f6f9;
    color: #566575;
    display: flex;
    align-items: center;
    gap: 7px;
    font-size: 12px;
    svg {
      width: 15px;
      flex: none;
    }
    svg:last-child {
      margin-left: auto;
      transition: transform 0.2s;
    }
    svg.rotated {
      transform: rotate(90deg);
    }
  }
  .flow-control-item {
    width: 100%;
    min-height: 40px;
    margin-top: 5px;
    padding: 0 8px;
    border-left: 3px solid transparent;
    background: transparent;
    color: #667685;
    display: grid;
    grid-template-columns: 24px minmax(0, 1fr);
    align-items: center;
    text-align: left;
    span {
      font-size: 11px;
    }
    b {
      overflow: hidden;
      font-size: 12px;
      font-weight: 500;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    &:hover,
    &.active {
      border-left-color: #1687f8;
      background: #edf6ff;
      color: #1687f8;
    }
  }
  .flow-control-aux {
    margin-top: 12px;
    padding: 12px 5px 0;
    border-top: 1px solid #edf0f3;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    color: #7e8b98;
    font-size: 11px;
  }
}
.budget-subsection-title {
  margin: 2px 0 10px;
  padding-left: 9px;
  border-left: 3px solid #9fc9f3;
  color: #4a5968;
  font-size: 13px;
  font-weight: 600;
}
.budget-subsection-title.transaction-title {
  margin-top: 2px;
}
.flow-status-reminders {
  margin-top: 14px;
  padding: 12px 5px 0;
  border-top: 1px solid #e8edf2;
  > div {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 5px;
    color: #526170;
    font-size: 12px;
  }
  > div span {
    min-width: 20px;
    padding: 1px 6px;
    border-radius: 9px;
    background: #fff1db;
    color: #c97800;
    font-size: 10px;
    text-align: center;
  }
  > button {
    width: 100%;
    min-height: 34px;
    padding: 9px 4px;
    border: 0;
    border-bottom: 1px dashed #e8edf2;
    background: transparent;
    color: #697887;
    font-size: 11px;
    line-height: 1.45;
    text-align: left;
    outline: none;
    cursor: pointer;
  }
  > button:hover,
  > button:focus,
  > button:active {
    background: #fafcff;
  }
  > button::before {
    display: inline-block;
    width: 6px;
    height: 6px;
    margin-right: 7px;
    border-radius: 50%;
    background: #e89a23;
    content: "";
  }
  .risk-value {
    margin: 0 2px;
    color: #d9363e;
    font-weight: 700;
    white-space: nowrap;
  }
  .reminder-value {
    margin: 0 2px;
    color: #ad6800;
    font-weight: 600;
    white-space: nowrap;
  }
  > button.risk-item {
    min-height: 46px;
    display: grid;
    grid-template-columns: 6px minmax(0, 1fr) auto;
    align-items: center;
    column-gap: 8px;
  }
  > button.risk-item::before {
    margin-right: 0;
    background: #d9363e;
  }
  > button.risk-item > span {
    min-width: 0;
    color: #596b7d;
    line-height: 18px;
  }
  .risk-status-tag {
    padding: 1px 5px;
    border: 1px solid #ffccc7;
    border-radius: 8px;
    background: #fff1f0;
    color: #cf1322;
    font-size: 10px;
    font-weight: 700;
    line-height: 16px;
    white-space: nowrap;
  }
}
.contract-status-reminders {
  padding-top: 14px;
}
.contract-status-reminders > div {
  margin-bottom: 8px;
}
.contract-status-reminders > div span {
  padding: 2px 7px;
  border: 1px solid #f5d9a5;
  background: #fff8eb;
  white-space: nowrap;
}
.contract-status-reminders > button.risk-item {
  margin-bottom: 6px;
  padding: 10px 9px;
  border: 1px solid transparent;
  border-bottom-color: #edf1f5;
  border-radius: 5px;
}
.contract-status-reminders > button.risk-critical {
  border-color: #ffe1df;
  background: #fffafa;
}
.contract-status-reminders > button.risk-critical:hover {
  background: #fff4f3;
}
.contract-status-reminders > button.risk-amount {
  grid-template-columns: 6px minmax(0, 1fr);
  row-gap: 4px;
}
.contract-status-reminders > button.risk-amount .risk-value {
  grid-column: 2;
  justify-self: start;
  margin: 0;
  font-size: 12px;
}
.contract-status-reminders > button.risk-normal {
  grid-template-columns: 6px minmax(0, 1fr) auto;
  background: #fffdf8;
}
.contract-status-reminders > button.risk-normal::before {
  background: #e89a23;
}

/* 创建采购合同附件与备注视觉样板：紧凑上传区、统一高度和文件展示节奏。 */
.contract-edit-page .contract-file-table-toolbar,
.contract-edit-page .supporting-file-upload-row {
  box-sizing: border-box;
  width: 100%;
  min-height: 28px;
  margin: 8px 0 12px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: flex-start;
  gap: 10px;
}
.contract-edit-page .contract-file-table-toolbar span,
.contract-edit-page .supporting-file-upload-row span {
  color: #8796a7;
  font-size: 12px;
}
.contract-edit-page :deep(.compact-upload-trigger.el-button) {
  min-height: 24px;
  height: 24px;
  padding: 0 4px;
  border: 0;
  background: transparent;
  font-size: 13px;
  font-weight: 500;
}
.contract-edit-page :deep(.compact-upload-trigger.el-button .el-icon) {
  font-size: 14px;
}
.contract-edit-page.type-purchase .contract-file-table :deep(.el-table__cell) {
  padding-top: 8px;
  padding-bottom: 8px;
}
.contract-edit-page.type-purchase .contract-supporting-files {
  margin-top: 16px;
  padding-top: 0;
  border-top: 0;
}
.contract-edit-page.type-purchase .supporting-file-empty {
  min-height: 42px;
  display: flex;
  align-items: center;
  padding: 0 12px;
  border-radius: 4px;
  background: #f7f9fb;
}
.flow-module-control {
  position: relative;
  width: 300px;
  flex: 0 0 300px;
  box-sizing: border-box;
  padding: 10px 12px;
  border-left: 0;
  background: #eef1f5;
  overflow: visible;
  &.collapsed {
    width: 48px;
    flex-basis: 48px;
    padding: 10px 5px;
    background: #fff;
  }
}
.flow-revenue-summary,
.flow-navigation-card,
.flow-status-reminders {
  box-sizing: border-box;
  margin: 0 0 10px;
  padding: 13px 14px;
  border: 1px solid #dfe6ed;
  border-radius: 6px;
  background: #fff;
}
.flow-revenue-summary {
  header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 8px;
    color: #3d4a57;
    font-size: 13px;
  }
  header span {
    color: #98a3ae;
    font-size: 10px;
  }
  > div {
    min-height: 40px;
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    align-items: center;
    gap: 14px;
    border-bottom: 1px dashed #e7ecf1;
  }
  > div span {
    min-width: 0;
    color: #7b8997;
    font-size: 12px;
    line-height: 18px;
  }
  > div b {
    color: #303b47;
    font-size: 15px;
    white-space: nowrap;
  }
  > button {
    width: 100%;
    min-height: 34px;
    padding: 9px 0 0;
    background: transparent;
    color: #1687f8;
    font-size: 12px;
    text-align: right;
  }
}
.flow-navigation-card {
  padding: 10px 8px;
  .flow-control-toggle {
    background: transparent;
    font-weight: 600;
  }
  .flow-control-item {
    grid-template-columns: 25px minmax(0, 1fr) auto;
    column-gap: 5px;
  }
  .flow-control-item b {
    overflow: visible;
    font-size: 12px;
    text-overflow: clip;
    white-space: normal;
    line-height: 17px;
  }
  .flow-control-item em {
    font-size: 10px;
    font-style: normal;
    white-space: nowrap;
  }
  .flow-control-item em.done {
    color: #19a778;
  }
  .flow-control-item em.warning {
    color: #cf7900;
  }
  .flow-control-item em.empty {
    color: #98a3ad;
  }
}
.flow-status-reminders {
  margin-top: 0;
  padding: 13px 14px;
  border-top: 1px solid #dfe6ed;
}
.flow-module-control .collapsed-toggle {
  position: relative;
  padding: 0;
  justify-content: center;
  svg:last-child {
    display: none;
  }
  em {
    position: absolute;
    top: -5px;
    right: -3px;
    min-width: 16px;
    height: 16px;
    padding: 0 3px;
    border-radius: 8px;
    background: #f39828;
    color: #fff;
    font-size: 10px;
    font-style: normal;
    line-height: 16px;
  }
}
.budget-approval-summary {
  box-sizing: border-box;
  width: 100%;
  margin: 0 0 10px;
  padding: 16px 20px;
  border: 1px solid #dfe6ed;
  border-radius: 7px;
  background: #fff;
  display: grid;
  grid-template-columns: minmax(420px, 1.25fr) minmax(520px, 1fr);
  align-items: center;
  gap: 24px;
}
.approval-document-header {
  box-sizing: border-box;
  min-height: 168px;
  margin: 10px 18px 0;
  padding: 12px 16px 0;
  border: 1px solid #e1e7ed;
  border-radius: 5px;
  display: block;
}
.budget-approval-header-content {
  width: 100%;
  .eyebrow {
    margin-bottom: 6px;
  }
}
.approval-header-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
  h1 {
    font-size: 19px;
  }
}
.approval-header-body {
  display: block;
}
.approval-summary-identity {
  min-width: 0;
  > div {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .approval-summary-code {
    max-width: 260px;
    overflow: hidden;
    color: #536170;
    font-size: 13px;
    font-weight: 600;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  p {
    margin: 7px 0 10px;
    color: #6d7a88;
    font-size: 12px;
  }
  p strong {
    color: #4e5c6a;
    font-weight: 500;
  }
  p i {
    display: inline-block;
    height: 14px;
    margin: 0 16px;
    border-left: 1px solid #d9dfe6;
    vertical-align: middle;
  }
}
.approval-summary-metrics {
  min-width: 0;
  min-height: 45px;
  border-top: 1px solid #e7ebf0;
  background: transparent;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 260px));
  align-items: center;
  > div {
    min-width: 0;
    padding: 0 22px;
    border-right: 1px solid #e4e8ed;
    display: flex;
    align-items: baseline;
    gap: 10px;
  }
  > div:first-child {
    padding-left: 0;
  }
  > div:last-child {
    border-right: 0;
  }
  span {
    color: #8793a0;
    font-size: 12px;
    white-space: nowrap;
  }
  strong {
    color: #303b47;
    font-size: 16px;
    font-weight: 600;
    white-space: nowrap;
  }
  strong.positive {
    color: #16a34a;
  }
}
.budget-detail-view,
.budget-approval-view {
  #basic :deep(.el-col-6),
  #basic :deep(.el-col-8) {
    max-width: 25%;
    flex: 0 0 25%;
  }
  #basic :deep(.el-row),
  #plan .plan-form :deep(.el-row) {
    row-gap: 0;
  }
  #basic :deep(.el-form-item),
  #plan .plan-form :deep(.el-form-item) {
    display: block;
    min-height: 0;
    margin-bottom: 12px;
    border: 0;
    overflow: visible;
  }
  #basic :deep(.el-form-item__label),
  #plan .plan-form :deep(.el-form-item__label) {
    display: block;
    box-sizing: border-box;
    min-height: 0;
    margin: 0;
    padding: 0 0 6px;
    background: transparent;
    color: #5f6f80;
    line-height: 20px;
    font-size: 12px;
    font-weight: 400;
  }
  #basic :deep(.el-form-item__content),
  #plan .plan-form :deep(.el-form-item__content) {
    display: block;
    min-width: 0;
    min-height: 0;
    padding: 0;
    background: transparent;
  }
  #basic :deep(.el-form-item.is-required .el-form-item__label::before),
  #plan :deep(.el-form-item.is-required .el-form-item__label::before) {
    display: none;
  }
  article :deep(.el-input__wrapper),
  article :deep(.el-select__wrapper),
  article :deep(.el-input-number),
  article :deep(.el-textarea__inner) {
    min-height: 34px;
    padding-right: 11px;
    padding-left: 11px;
    border: 0;
    border-radius: 4px;
    background: #f5f7fa !important;
    box-shadow: 0 0 0 1px #e1e7ee inset !important;
  }
  article :deep(.el-input-number) {
    width: 100%;
  }
  article :deep(.el-input-number .el-input__wrapper) {
    padding-right: 11px;
    padding-left: 11px;
  }
  article :deep(.el-input-number__decrease),
  article :deep(.el-input-number__increase),
  article :deep(.el-select__caret) {
    display: none;
  }
  article :deep(.el-input__inner),
  article :deep(.el-select__selected-item),
  article :deep(.el-textarea__inner) {
    color: #4f5d6b !important;
    font-weight: 400;
    -webkit-text-fill-color: #4f5d6b !important;
  }
  #basic .field-tip {
    display: none;
  }
  #plan .plan-form :deep(.el-textarea__inner) {
    min-height: 72px !important;
    padding-top: 8px;
    resize: none;
  }
  .detail-approval-info .approval-extra-info {
    margin-top: 12px;
  }
}
@media (max-width: 1500px) {
  .budget-approval-summary {
    grid-template-columns: minmax(360px, 1fr) minmax(460px, 1fr);
    gap: 16px;
  }
  .approval-summary-metrics > div {
    padding-right: 10px;
    padding-left: 10px;
  }
  .approval-summary-metrics > div:first-child {
    padding-left: 0;
  }
}
@media (max-width: 1440px) {
  .flow-module-control {
    width: 260px;
    flex-basis: 260px;
    padding-right: 10px;
    padding-left: 10px;
  }
  .flow-revenue-summary,
  .flow-navigation-card,
  .flow-status-reminders {
    padding-right: 12px;
    padding-left: 12px;
  }
}

/* Contract pages follow the budget create/detail/approval master layouts. */
.contract-edit-page,
.contract-detail-page {
  > .document-scroll {
    margin-right: 300px;
  }
  > .contract-side-directory {
    width: 300px;
    padding: 10px 12px;
    background: #eef1f5;
  }
  > .contract-side-directory .side-directory-title {
    min-height: 38px;
    margin-bottom: 8px;
    padding: 0 12px;
    background: #fff;
    border: 1px solid #dfe6ed;
    border-radius: 6px;
  }
  > .contract-side-directory > button {
    min-height: 42px;
    margin-top: 0;
    padding: 0 12px;
    background: #fff;
  }
  > .contract-side-directory > button + button {
    border-top: 1px solid #edf1f5;
  }
  .contract-status-reminders {
    margin-top: 12px;
  }
}
.contract-edit-page {
  background: #fff;
  > .document-header {
    width: 100%;
    min-height: 56px;
    margin: 0;
    padding: 9px 18px;
    border: 0;
    border-bottom: 1px solid #dfe6ef;
    border-radius: 0;
  }
  > .document-header .eyebrow {
    display: none;
  }
  > .document-header h1 {
    font-size: 18px;
  }
  > .document-scroll {
    padding: 8px 16px 24px;
    background: #fff;
  }
  > .contract-side-directory {
    top: 57px;
  }
  .contract-block {
    box-sizing: border-box;
    width: 100%;
    max-width: none;
    margin: 0 0 8px;
    padding: 10px 14px 5px;
    border-color: #cfe0f5;
    border-radius: 6px;
  }
  .contract-block h3 {
    min-height: 26px;
    margin-bottom: 8px;
    padding-bottom: 7px;
    gap: 10px;
    font-size: 14px;
  }
  .contract-block h3 b {
    width: 22px;
    height: 22px;
    font-size: 12px;
  }
  :deep(.el-form-item) {
    margin-bottom: 10px;
  }
  :deep(.el-form-item__label) {
    padding-bottom: 6px;
    color: #5f6f80;
    font-size: 12px;
    line-height: 20px;
  }
  :deep(.el-input__wrapper),
  :deep(.el-select__wrapper),
  :deep(.el-input-number) {
    min-height: 32px;
  }
  .contract-block :deep(.el-row > .el-col-8) {
    max-width: 25%;
    flex: 0 0 25%;
  }
  .contract-block :deep(.el-row > .el-col-12) {
    max-width: 50%;
    flex: 0 0 50%;
  }
  .contract-block :deep(.el-row > .el-col-16) {
    max-width: 50%;
    flex: 0 0 50%;
  }
  .contract-block :deep(.el-row > .el-col-24) {
    max-width: 100%;
    flex: 0 0 100%;
  }
  .bottom-actions {
    width: 100%;
    max-width: none;
    box-sizing: border-box;
    margin: 4px 0 0;
    padding: 10px 0 2px;
    border: 0;
  }
}
.contract-detail-page {
  > .document-header {
    min-height: 72px;
    padding: 12px 22px;
  }
  > .document-header .budget-create-header-actions {
    align-self: center;
  }
  > .document-scroll {
    padding: 10px 16px 42px;
  }
  > .contract-side-directory {
    top: 73px;
  }
  .section-card {
    margin-bottom: 8px;
    padding: 12px 16px 13px;
    border-color: #e1e7ed;
    border-radius: 5px;
  }
  .section-heading {
    min-height: 28px;
    margin-bottom: 10px;
    padding-bottom: 9px;
  }
  .contract-key-summary {
    margin-bottom: 8px;
    padding: 12px 16px;
    border-color: #e1e7ed;
    border-radius: 5px;
  }
  .contract-key-summary strong {
    font-size: 18px;
  }
  .section-card :deep(.el-row > .el-col-8) {
    max-width: 25%;
    flex: 0 0 25%;
  }
  .section-card :deep(.el-row > .el-col-12) {
    max-width: 50%;
    flex: 0 0 50%;
  }
  .section-card :deep(.el-row > .el-col-16) {
    max-width: 50%;
    flex: 0 0 50%;
  }
  .section-card :deep(.el-row > .el-col-24) {
    max-width: 100%;
    flex: 0 0 100%;
  }
}
.contract-approval-header {
  box-sizing: border-box;
  min-height: 168px !important;
  margin: 10px 316px 0 16px;
  padding: 12px 16px 0 !important;
  border: 1px solid #e1e7ed !important;
  border-radius: 5px;
  align-items: flex-start !important;
}
.contract-approval-header .title-block {
  width: 100%;
}
.contract-approval-header .eyebrow {
  margin-bottom: 6px;
}
.contract-approval-header h1 {
  font-size: 19px;
}
.contract-approval-header .budget-create-header-actions {
  position: absolute;
  top: 23px;
  right: 324px;
}
.contract-approval-metrics {
  min-height: 45px;
  margin-top: 10px;
  border-top: 1px solid #e7ebf0;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 260px));
  align-items: center;
}
.contract-approval-metrics > div {
  min-width: 0;
  padding: 0 22px;
  border-right: 1px solid #e4e8ed;
  display: flex;
  align-items: baseline;
  gap: 10px;
}
.contract-approval-metrics > div:first-child {
  padding-left: 0;
}
.contract-approval-metrics > div:last-child {
  border-right: 0;
}
.contract-approval-metrics span {
  color: #8793a0;
  font-size: 12px;
  white-space: nowrap;
}
.contract-approval-metrics strong {
  color: #303b47;
  font-size: 16px;
  font-weight: 600;
  white-space: nowrap;
}
.contract-approval-metrics strong.positive {
  color: #16a34a;
}
@media (max-width: 1440px) {
  .contract-edit-page > .document-scroll,
  .contract-detail-page > .document-scroll {
    margin-right: 260px;
  }
  .contract-edit-page > .contract-side-directory,
  .contract-detail-page > .contract-side-directory {
    width: 260px;
    padding-right: 10px;
    padding-left: 10px;
  }
  .contract-approval-header {
    margin-right: 276px;
  }
  .contract-approval-header .budget-create-header-actions {
    right: 284px;
  }
  .contract-edit-page .contract-block :deep(.el-row > .el-col-8),
  .contract-detail-page .section-card :deep(.el-row > .el-col-8) {
    max-width: 33.3333%;
    flex-basis: 33.3333%;
  }
}
@media (max-width: 1180px) {
  .contract-edit-page .contract-block :deep(.el-row > .el-col-8),
  .contract-detail-page .section-card :deep(.el-row > .el-col-8),
  .contract-edit-page .contract-block :deep(.el-row > .el-col-12),
  .contract-detail-page .section-card :deep(.el-row > .el-col-12),
  .contract-edit-page .contract-block :deep(.el-row > .el-col-16),
  .contract-detail-page .section-card :deep(.el-row > .el-col-16) {
    max-width: 50%;
    flex-basis: 50%;
  }
}

@media (max-width: 1280px) {
  .flow-module-control:not(.collapsed) {
    width: 220px;
    flex-basis: 220px;
  }
  .flow-revenue-summary > div {
    gap: 8px;
  }
  .flow-revenue-summary > div span {
    font-size: 11px;
  }
  .flow-revenue-summary > div b {
    font-size: 13px;
  }
}
:global(.active-directory-item) {
  color: #1687f8;
  font-weight: 600;
}
.contract-detail-toolbar-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
.contract-local-attention,
.contract-local-status {
  min-height: 38px;
  margin: -4px 0 12px;
  padding: 9px 12px;
  border-radius: 4px;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  svg {
    width: 16px;
    flex: none;
  }
}
.contract-local-attention {
  color: #94600b;
  background: #fff8eb;
  svg {
    color: #d98a13;
  }
}
.contract-local-status {
  margin-top: 12px;
  color: #526f89;
  background: #f2f8fe;
  svg {
    color: #1687f8;
  }
}
:global(.el-dropdown-menu__item.is-current-contract-module) {
  color: #1687f8;
  background: #ecf5ff;
}
:global(.el-dropdown-menu__item small) {
  margin-left: 36px;
  color: #909ca8;
  font-size: 11px;
}
.contract-subtitle {
  margin: 12px 0 9px;
  color: #596775;
  font-size: 13px;
}
.budget-reference-block {
  .contract-subtitle:first-child {
    margin-top: 0;
  }
  :deep(.el-descriptions__label) {
    color: #667685;
    font-weight: 500;
  }
}
.contract-budget-plan {
  align-items: start;
  .metrics {
    min-width: 0;
  }
  .contract-subtitle {
    margin: 0 0 16px;
    padding: 0 0 12px;
    border-bottom: 1px solid #edf0f3;
    border-radius: 0;
    background: transparent;
    color: #323a45;
    font-size: 15px;
    font-weight: 600;
  }
}
.contract-management-page {
  .filters {
    justify-content: flex-end;
    .el-input {
      margin-left: 0;
    }
  }
}
.contract-prototype-content > .contract-block:first-child {
  :deep(.el-row > .el-col:first-child),
  :deep(.el-row > .el-col:nth-child(6)) {
    display: none;
  }
  :deep(.el-input),
  :deep(.el-select) {
    pointer-events: none;
  }
  :deep(.el-input__wrapper),
  :deep(.el-select__wrapper) {
    background: #f5f7fa;
    box-shadow: 0 0 0 1px #e4e7ed inset;
  }
}
.upload-contract-code {
  max-width: 460px;
  margin-bottom: 4px;
}
.compact-file-upload {
  min-height: 40px;
  display: flex;
  align-items: center;
  gap: 12px;
  color: #8995a1;
  font-size: 12px;
}
.archive-history-summary {
  margin: 0 0 14px;
  padding: 10px 12px;
  border: 1px solid #d8e9fb;
  border-radius: 4px;
  background: #f5faff;
  display: flex;
  align-items: center;
  gap: 14px;
  color: #73808d;
  font-size: 12px;
  strong {
    color: #44515f;
  }
}
.archive-file-action {
  min-height: 32px;
  display: flex;
  align-items: center;
  gap: 10px;
  &::after {
    color: #98a3ad;
    font-size: 11px;
    content: "支持 PDF、JPG、PNG，最多10个，单个不超过100MB";
  }
}
.archive-history-title {
  margin: 4px 0 10px;
  padding-top: 14px;
  border-top: 1px solid #edf0f3;
  color: #44515f;
  font-size: 13px;
  font-weight: 600;
  span {
    margin-left: 8px;
    color: #929da8;
    font-size: 12px;
    font-weight: 400;
  }
}
.contract-file-table {
  margin-top: 14px;
}
.association-context {
  box-sizing: border-box;
  width: 100%;
  max-width: 1400px;
  margin-right: auto;
  margin-left: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 18px;
  border: 1px solid #cfe4fb;
  border-radius: 6px 6px 0 0;
  background: #f5faff;
  > div {
    display: flex;
    align-items: center;
    gap: 12px;
  }
  strong {
    display: flex;
    align-items: center;
    gap: 9px;
    color: #27313a;
    font-size: 15px;
    b {
      color: #1687f8;
      font: 700 14px/1 monospace;
    }
  }
}
.contract-prototype-content {
  > :nth-child(1) {
    order: 1;
  }
  > .association-context {
    order: 2;
    margin-bottom: -11px;
    border-radius: 6px 6px 0 0;
  }
  > :nth-child(3) {
    order: 3;
    border-top: 0;
    border-radius: 0;
  }
  > :nth-child(4) {
    order: 4;
  }
  > .contract-list-block {
    order: 5;
  }
  > .contract-info-block {
    order: 6;
  }
  > .contract-terms-fields {
    order: 7;
  }
  > .contract-files-block {
    order: 8;
  }
  > .downstream-task-block {
    order: 9;
  }
  > .related-order-block {
    order: 10;
  }
}
.contract-prototype-content > .budget-reference-block {
  margin-top: -11px;
  margin-bottom: 0;
  border-top: 0;
  border-bottom: 0;
  border-radius: 0;
  h3 b {
    display: none;
  }
  h3 {
    margin: 0 0 18px;
    padding: 0 0 16px;
    border: 0;
    border-bottom: 1px solid #edf0f3;
    border-radius: 0;
    background: transparent;
    color: #323a45;
    font-size: 15px;
    font-weight: 600;
  }
}
.contract-prototype-content > .budget-reference-block:nth-child(4) {
  margin-bottom: 10px;
  border-top: 0;
  border-bottom: 1px solid #e7eaf0;
  border-radius: 0 0 6px 6px;
}
.contract-prototype-content > .budget-reference-block:nth-child(4) > h3 {
  display: none;
}
.contract-budget-plan :deep(.el-descriptions__body tr:last-child) {
  display: none;
}
.source-budget-attachments {
  margin-top: 18px;
  padding-top: 0;
  border-top: 0;
  h4 {
    margin: 0 0 12px;
    padding: 0 0 12px;
    border-bottom: 1px solid #edf0f3;
    border-radius: 0;
    background: transparent;
    color: #323a45;
    font-size: 15px;
    font-weight: 600;
  }
}
.source-budget-file-note {
  margin: 3px 0 0;
  color: #667685;
  font-size: 12px;
  line-height: 18px;
  b {
    color: #8793a0;
    font-weight: 500;
  }
}
.budget-reference-block :deep(.el-collapse) {
  margin-top: 18px;
  border: 0;
}
.budget-reference-block :deep(.el-collapse-item__header) {
  height: 38px;
  padding: 0 12px;
  border: 0;
  border-radius: 4px;
  background: #f5f8fb;
  color: #44515f;
  font-weight: 600;
}
.budget-reference-block :deep(.el-collapse-item__wrap) {
  border: 0;
}
.related-budget-details {
  padding-top: 8px;
  padding-bottom: 10px;
}
.related-budget-details :deep(.el-collapse) {
  margin-top: 0;
}
.related-budget-details :deep(.el-collapse-item) {
  margin-bottom: 8px;
}
.related-budget-details :deep(.el-collapse-item__header) {
  height: 48px;
  padding: 0 16px;
  border: 1px solid #edf0f3;
  background: #f8fafc;
}
.related-budget-details :deep(.el-collapse-item__content) {
  padding: 16px 4px 8px;
}
.related-budget-collapse-title {
  display: flex;
  align-items: center;
  gap: 14px;
  min-width: 0;
  strong {
    color: #323a45;
    font-size: 15px;
  }
  span {
    color: #8a98a8;
    font-size: 13px;
    font-weight: 400;
  }
}
.related-budget-details .source-budget-attachments {
  margin-top: 0;
}
.contract-goods-alert-summary {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  margin: 0 0 12px;
  padding: 9px 12px;
  border: 1px solid #f4d9a6;
  border-radius: 5px;
  background: #fffaf0;
}
.contract-goods-alert-summary strong { color: #9a5d00; font-size: 13px; }
.contract-goods-alert-summary button { padding: 3px 9px; border: 1px solid #efc97f; border-radius: 12px; background: #fff; color: #a66500; font-size: 12px; cursor: pointer; }
.budget-change-records {
  margin-top: 20px;
}
.budget-change-heading {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0 0 10px;
  padding: 10px 12px;
  border-radius: 4px;
  background: #edf5fd;
  color: #27313a;
  font-size: 14px;
  span {
    color: #7f8c99;
    font-size: 12px;
    font-weight: 400;
  }
}
.budget-change-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.budget-change-list :deep(.el-collapse-item) {
  overflow: hidden;
  border: 1px solid #dfe5ec;
  border-radius: 5px;
}
.budget-change-list :deep(.el-collapse-item__header) {
  height: 46px;
  padding: 0 14px;
  border-left: 4px solid #8ec5ff;
  border-radius: 0;
  background: #f7f9fc;
}
.budget-change-list
  :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  border-left-color: #1687f8;
  background: #f1f7fe;
}
.budget-change-list :deep(.el-collapse-item__content) {
  padding: 0;
}
.change-batch-body {
  margin-left: 18px;
  padding: 12px 14px 16px;
  border-left: 2px solid #e3edf7;
  background: #fff;
}
.change-batch-title {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 10px;
  strong {
    color: #323a45;
  }
  span {
    color: #7f8c99;
    font-size: 12px;
    &:first-of-type {
      margin-left: auto;
    }
  }
}
.change-batch-summary {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 22px;
  padding: 9px 13px;
  border: 1px solid #e7eaf0;
  border-radius: 4px;
  background: #fafbfd;
  color: #667685;
  font-size: 12px;
}
.change-section {
  margin-top: 16px;
  h5 {
    display: flex;
    align-items: center;
    gap: 7px;
    margin: 0 0 9px;
    color: #44515f;
    font-size: 13px;
    &::before {
      width: 3px;
      height: 14px;
      border-radius: 2px;
      background: #9bbfe4;
      content: "";
    }
  }
}
.changed-value {
  color: #1687f8;
  font-weight: 600;
}
.change-value {
  font-weight: 600;
  &.increase {
    color: #e67e22;
  }
  &.decrease {
    color: #13a884;
  }
}
.changed-cell {
  display: inline-block;
  min-width: 100%;
  margin: -6px -10px;
  padding: 6px 10px;
  background: #fff1c7;
  color: #9a6400;
  font-weight: 600;
}
.contract-change-history-list {
  border: 0;
}
.contract-change-history-list :deep(.el-collapse-item) {
  overflow: hidden;
  margin-bottom: 10px;
  border: 1px solid #dfe5ec;
  border-radius: 5px;
}
.contract-change-history-list :deep(.el-collapse-item__header) {
  height: 48px;
  padding: 0 14px;
  border: 0;
  border-left: 4px solid #8ec5ff;
  background: #f7f9fc;
}
.contract-change-history-list :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  border-left-color: #1687f8;
  background: #f1f7fe;
}
.contract-change-history-list :deep(.el-collapse-item__wrap) {
  border: 0;
}
.contract-change-history-list :deep(.el-collapse-item__content) {
  padding: 0;
}
.contract-change-history-title {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  min-width: 0;
}
.contract-change-history-title strong {
  color: #323a45;
  font-size: 14px;
}
.contract-change-history-title > span {
  color: #7f8c99;
  font-size: 12px;
  font-weight: 400;
}
.contract-change-history-title .contract-change-history-count {
  margin-left: auto;
}
.contract-change-history-body {
  padding: 16px 16px 18px;
  background: #fff;
}
.contract-change-history-meta {
  display: grid;
  grid-template-columns: minmax(260px, 1.4fr) minmax(190px, 1fr) minmax(210px, 1fr);
  gap: 18px;
  padding: 12px 14px;
  border: 1px solid #e7edf4;
  border-radius: 4px;
  background: #fafbfd;
}
.contract-change-history-meta > div {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
}
.contract-change-history-meta span {
  color: #8290a0;
  font-size: 12px;
}
.contract-change-history-meta strong,
.contract-change-history-meta :deep(.el-link) {
  align-self: flex-start;
  font-size: 13px;
}
.contract-change-history-section {
  margin-top: 18px;
}
.contract-change-history-section > h4 {
  box-sizing: border-box;
  min-height: 30px;
  margin: 16px 0 10px;
  padding: 4px 0 4px 10px;
  border-left: 3px solid #9fc9f3;
  color: #44515f;
  font-size: 13px;
  font-weight: 600;
  line-height: 22px;
}
.contract-change-history-section > h4::before {
  content: none;
}
.contract-change-history-delta {
  color: #d36b28;
  font-weight: 600;
}
.contract-history-goods-table :deep(.el-table__body tr:nth-child(even) td),
.contract-change-goods-compare-table :deep(.el-table__body tr:nth-child(even) td) {
  background: #fbfdff;
}
.contract-history-goods-table :deep(td.contract-history-changed-cell),
.contract-change-goods-compare-table :deep(td.contract-history-changed-cell) {
  background: #fff0bf;
  color: #293747;
  font-weight: 600;
}
.contract-change-goods-compare-table :deep(.el-table__body tr:nth-child(odd):not(:first-child) td) {
  border-top: 7px solid #f3f6f9;
}
.contract-change-field-diff-block {
  margin-bottom: 12px;
}
.contract-change-field-diff-note {
  margin-bottom: 8px;
  color: #8593a2;
  font-size: 12px;
  line-height: 20px;
}
.contract-change-field-diff-table :deep(td.contract-change-field-diff-value) {
  background: #fff0bf;
  color: #293747;
  font-weight: 600;
}
.contract-change-field-diff-table :deep(td.contract-change-field-diff-change) {
  color: #d05f3b;
  font-weight: 600;
}
.contract-change-full-info-collapse {
  margin-top: 12px;
  border: 0;
}
.contract-change-full-info-collapse :deep(.el-collapse-item) {
  margin-bottom: 10px;
  overflow: hidden;
  border: 1px solid #e1e8f0;
  border-radius: 5px;
}
.contract-change-full-info-collapse :deep(.el-collapse-item__header) {
  min-height: 44px;
  padding: 0 14px;
  border-bottom: 0;
  background: #f8fafc;
}
.contract-change-full-info-collapse :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  border-bottom: 1px solid #e8edf3;
}
.contract-change-full-info-collapse :deep(.el-collapse-item__wrap) {
  border-bottom: 0;
}
.contract-change-full-info-collapse :deep(.el-collapse-item__content) {
  padding-bottom: 0;
}
.contract-change-full-info-collapse .contract-change-contract-group {
  margin-top: 0;
  border: 0;
  border-radius: 0;
}
.contract-change-tertiary-title {
  min-height: auto;
  margin: 16px 0 10px;
  padding: 0;
  border: 0;
  background: transparent;
  color: #526579;
  font-size: 13px;
  font-weight: 600;
  line-height: 20px;
}
@media (max-width: 1280px) {
  .contract-change-history-meta {
    grid-template-columns: 1fr 1fr;
  }
}
.budget-goods-change-table :deep(.el-table__body tr:nth-child(2) td) {
  background: #fbfdff;
}
.contract-prototype-content > :nth-child(6) {
  margin-bottom: -11px;
  border-radius: 6px 6px 0 0;
}
.contract-prototype-content > .contract-terms-fields {
  margin-top: 0;
  margin-bottom: 0;
  border-top: 0;
  border-bottom: 0;
  border-radius: 0;
  h3 {
    display: none;
  }
}
.contract-prototype-content > .contract-files-block {
  margin-top: -11px;
  border-top: 0;
  border-radius: 0 0 6px 6px;
  h3 {
    margin-bottom: 14px;
    padding: 9px 12px;
    border: 0;
    border-radius: 4px;
    background: #f5f8fb;
    font-size: 13px;
    b {
      display: none;
    }
  }
}
.contract-content-subtitle {
  margin: 0 0 14px;
  padding: 9px 12px;
  border-radius: 4px;
  background: #f5f8fb;
  color: #44515f;
  font-size: 13px;
}
.generate-contract-action {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 14px;
  border: 1px dashed #b9d8f7;
  border-radius: 5px;
  background: #f8fbff;
  div {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }
  strong {
    font-size: 13px;
  }
  span {
    color: #8995a1;
    font-size: 12px;
  }
}
.contract-info-generate-action {
  box-sizing: border-box;
  width: 100%;
  min-height: 0;
  margin-top: 2px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  display: block;
  :deep(.el-button) {
    min-width: 96px;
    min-height: 32px;
  }
}
.contract-generate-field-label {
  margin-bottom: 7px;
  color: #667685;
  font-size: 12px;
  line-height: 20px;
}
.contract-info-generate-action .contract-generate-field-content {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
  width: 100%;
  min-height: 32px;
  span {
    color: #8a97a5;
    font-size: 12px;
  }
}
.contract-file-section-heading {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
  margin-bottom: 8px;
  .contract-content-subtitle {
    width: auto;
    margin: 0;
  }
}
.contract-file-table-toolbar {
  display: flex;
  align-items: center;
  gap: 12px;
  min-height: 36px;
  margin: 4px 0 10px;
  span {
    color: #8a97a5;
    font-size: 12px;
  }
}
.framework-agreement-selector {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 8px;
  width: 100%;
  cursor: pointer;
}
.framework-agreement-selector :deep(.el-input__wrapper) { cursor: pointer; }
.framework-proof-file-field {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px 10px;
  min-height: 32px;
}
.framework-proof-file-field > span {
  color: #8a98a8;
  font-size: 12px;
}
.legacy-dialog-placeholder {
  min-height: 150px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  color: #697b8d;
  text-align: center;
}
.legacy-dialog-placeholder > svg { width: 30px; height: 30px; color: #409eff; }
.legacy-dialog-placeholder > strong { color: #33465a; font-size: 15px; }
.legacy-dialog-placeholder > span { font-size: 12px; }
.contract-budget-title-summary.expanded {
  margin-bottom: 18px;
  padding: 12px 14px;
  border: 1px solid #e5edf5;
  border-radius: 5px;
  background: #f8fafc;
}
.contract-switch-pair {
  display: flex;
  align-items: flex-start;
  gap: 48px;
}
.contract-switch-pair > div { width: 220px; }
.contract-switch-pair :deep(.el-form-item) { margin-bottom: 12px; }
.goods-name-with-warning { display: inline-flex; align-items: center; gap: 5px; min-width: 0; }
.low-flow-warning-icon { flex: none; color: #d48806; font-size: 14px; line-height: 1; }
.contract-supporting-files { margin-top: 12px; padding-top: 0; border-top: 0; }
.contract-other-module {
  margin-top: 16px;
  padding-top: 4px;
  border-top: 1px solid #e8edf3;
}
.contract-other-module > .contract-field-group-title {
  margin-top: 0;
}
.contract-file-tertiary-label {
  margin: 4px 0 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid #edf1f5;
  color: #44515f;
  font-size: 14px;
  font-weight: 600;
}
.contract-operation-module {
  margin-top: 12px;
}
.supporting-file-heading { display: flex; align-items: center; min-height: 24px; }
.supporting-file-heading strong { display: block; margin: 0; color: #44515f; font-size: 13px; }
.supporting-file-heading span { color: #8a97a5; font-size: 12px; }
.supporting-file-upload-row {
  display: flex;
  align-items: center;
  gap: 12px;
  min-height: 36px;
  margin-top: 6px;
  span { color: #8a97a5; font-size: 12px; }
}
.supporting-file-list { margin-top: 8px; border: 1px solid #e5ebf2; border-radius: 5px; }
.supporting-file-row { display: grid; grid-template-columns: 18px minmax(0, 1fr) 90px auto auto; align-items: center; gap: 8px; min-height: 38px; padding: 5px 10px; border-bottom: 1px solid #edf1f5; }
.supporting-file-row:last-child { border-bottom: 0; }
.supporting-file-row > span { overflow: hidden; color: #44515f; font-size: 13px; text-overflow: ellipsis; white-space: nowrap; }
.supporting-file-row small { color: #8a97a5; font-size: 12px; }
.supporting-file-empty { margin-top: 8px; padding: 9px 10px; border-radius: 4px; background: #f8fafc; color: #9aa5b1; font-size: 12px; }
.contract-code-action {
  width: 100%;
  display: flex;
  gap: 8px;
}
.goods-quantity-action {
  display: flex;
  align-items: center;
  gap: 7px;
  min-width: 0;
  :deep(.el-input-number) {
    min-width: 0;
    flex: 1;
  }
  :deep(.el-link) {
    flex: none;
    font-size: 12px;
  }
}
.required-column {
  margin-right: 3px;
  color: #f05a5a;
}
.column-help-icon {
  width: 14px;
  height: 14px;
  margin-left: 4px;
  vertical-align: -2px;
  color: #91a0af;
}
.mode-framework .contract-terms-fields {
  display: none;
}
.mode-upload .contract-terms-fields :deep(.el-row > .el-col:nth-child(1)),
.mode-upload .contract-terms-fields :deep(.el-row > .el-col:nth-child(2)),
.mode-upload .contract-terms-fields :deep(.el-row > .el-col:nth-child(3)) {
  display: none;
}
.type-sale.mode-generated
  .contract-terms-fields
  :deep(.el-row > .el-col:nth-child(3)) {
  display: none;
}
.contract-files-block > .contract-file-row {
  display: none;
}
.task-tab-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 12px;
  color: #7f8c98;
  font-size: 12px;
}
.sale-order-auto-task {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-height: 44px;
  padding: 8px 14px;
  border: 1px solid #dce8f5;
  border-radius: 6px;
  background: #f8fbff;
  > strong {
    color: #34495e;
    font-size: 14px;
  }
  &.is-readonly {
    margin-top: 4px;
  }
}
.single-task-heading {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  padding: 9px 12px;
  border-radius: 4px;
  background: #f5f8fb;
  color: #44515f;
  font-size: 13px;
  span {
    color: #8995a1;
    font-size: 12px;
  }
}
.contract-block {
  max-width: 1400px;
  width: 100%;
  margin: 0 auto 10px;
  padding: 17px 20px 4px;
  background: #fff;
  border: 1px solid #e7eaf0;
  border-radius: 6px;
  h3 {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 0 0 13px;
    padding-bottom: 12px;
    border-bottom: 1px solid #edf0f3;
    font-size: 15px;
    b {
      color: #1687f8;
      font: 700 0/1 monospace;
      &::before {
        counter-increment: contract-section;
        content: counter(contract-section, decimal-leading-zero);
        font-size: 18px;
      }
    }
  }
}
.contract-block h3 .module-title-action {
  margin-left: auto;
  flex: none;
  font-weight: 400;
}
.contract-budget-plan > div:first-child > .contract-subtitle {
  font-size: 0;
  &::after {
    content: "预算计划";
    font-size: 15px;
    font-weight: 600;
  }
}
.contract-terms-fields :deep(.el-row > .el-col:nth-child(4)),
.contract-terms-fields :deep(.el-row > .el-col:nth-child(5)),
.contract-terms-fields :deep(.el-row > .el-col:nth-child(6)) {
  display: none;
}
.primary-amount-field {
  :deep(.el-input__inner) {
    color: #323a45;
    font-weight: 600;
  }
}
.contract-amount {
  color: #1687f8;
  font-size: 15px;
}
.secondary-contract-info {
  margin-top: 14px;
  :deep(.el-collapse-item__header) {
    padding: 0 12px;
    border: 1px solid #e7eaf0;
    border-radius: 4px;
    background: #f7f9fb;
    color: #667685;
    font-weight: 600;
  }
  :deep(.el-collapse-item__wrap) {
    border: 0;
  }
  :deep(.el-collapse-item__content) {
    padding-top: 12px;
    padding-bottom: 0;
  }
}
.file-download-trigger {
  margin-left: 3px;
  padding: 0 3px;
}
.readonly-link-field {
  box-sizing: border-box;
  width: 100%;
  min-height: 32px;
  padding: 0 11px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  background: #f5f7fa;
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #1687f8;
  svg {
    width: 13px;
    transform: rotate(-135deg);
  }
}
.supplier-amount-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  > div {
    min-height: 84px;
    padding: 14px 16px;
    border: 1px solid #e7eaf0;
    border-radius: 5px;
    background: #f7f9fb;
    display: flex;
    flex-direction: column;
    gap: 7px;
    span,
    small {
      color: #87939e;
      font-size: 12px;
    }
    .el-link {
      align-self: flex-start;
      font-size: 18px;
      font-weight: 700;
    }
  }
}
.contract-list-block {
  padding-bottom: 16px;
}
.budget-attachment {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 12px;
  padding: 10px 12px;
  background: #f7f9fb;
  border-radius: 4px;
  font-size: 12px;
  > span {
    color: #667685;
    font-weight: 600;
  }
  small {
    color: #98a3ad;
  }
}
.contract-file-row,
.task-switch-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
  padding: 12px;
  border: 1px solid #e5e9ee;
  border-radius: 5px;
  .file-icon {
    display: grid;
    place-items: center;
    width: 38px;
    height: 38px;
    border-radius: 5px;
    color: #1687f8;
    background: #eaf4ff;
    font-size: 11px;
    font-weight: 700;
  }
  > div {
    flex: 1;
  }
  p {
    margin: 4px 0 0;
    color: #8c98a4;
    font-size: 12px;
  }
}
.upload-copy {
  padding: 10px;
  color: #667685;
  em {
    color: #1687f8;
    font-style: normal;
  }
  small {
    display: block;
    margin-top: 8px;
    color: #9aa5af;
  }
}
.contract-file-columns {
  display: grid;
  grid-template-columns: 120px 1fr 140px 110px 90px;
  gap: 12px;
  margin: 0 0 12px;
  padding: 9px 12px;
  color: #8a96a1;
  background: #f7f9fb;
  border-radius: 4px;
  font-size: 12px;
}
.secondary-contract-fields {
  padding-bottom: 8px;
  :deep(.el-collapse) {
    border: 0;
  }
  :deep(.el-collapse-item__header) {
    color: #667685;
    font-size: 13px;
  }
  :deep(.el-collapse-item__wrap) {
    border: 0;
  }
}
:deep(.el-form-item) {
  margin-bottom: 16px;
}
:deep(.el-form-item__label) {
  color: #667685;
  font-size: 12px;
}
:deep(.el-select),
:deep(.el-date-editor),
:deep(.el-input-number) {
  width: 100%;
}
:deep(.el-table th.el-table__cell) {
  background: #f6f8fa;
  color: #667685;
  font-weight: 600;
}
:deep(.el-steps) {
  margin-bottom: 22px;
}

/* 预算计划 / 收益测算：新建预算、预算详情、合同新增与详情统一使用同一套视觉结构。 */
.budget-readonly-page #plan .split-panel,
.contract-edit-page .contract-budget-plan,
.contract-detail-page .contract-budget-plan {
  grid-template-columns: minmax(620px, 65fr) minmax(330px, 35fr);
  gap: 22px;
  align-items: start;
}

.budget-readonly-page #plan .plan-form,
.budget-readonly-page #plan .metrics,
.contract-edit-page .contract-budget-plan > div:first-child,
.contract-edit-page .contract-budget-plan > .metrics,
.contract-detail-page .contract-budget-plan > div:first-child,
.contract-detail-page .contract-budget-plan > .metrics {
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
}

.budget-readonly-page #plan .metrics,
.contract-edit-page .contract-budget-plan > .metrics,
.contract-detail-page .contract-budget-plan > .metrics {
  padding-left: 22px;
  border-left: 1px solid #e4eaf1;
}

.budget-readonly-page #plan .plan-form :deep(.el-col-12),
.contract-edit-page .contract-budget-plan :deep(.el-col-12),
.contract-detail-page .contract-budget-plan :deep(.el-col-12) {
  max-width: 50%;
  flex: 0 0 50%;
}

.budget-readonly-page #plan .plan-form :deep(.el-col-24),
.contract-edit-page .contract-budget-plan :deep(.el-col-24),
.contract-detail-page .contract-budget-plan :deep(.el-col-24) {
  max-width: 100%;
  flex: 0 0 100%;
}

.budget-readonly-page #plan .plan-form :deep(.el-form-item),
.contract-edit-page .contract-budget-plan :deep(.el-form-item),
.contract-detail-page .contract-budget-plan :deep(.el-form-item) {
  display: block;
  min-height: 0;
  margin-bottom: 12px;
}

.budget-readonly-page #plan .plan-form :deep(.el-form-item__label),
.contract-edit-page .contract-budget-plan :deep(.el-form-item__label),
.contract-detail-page .contract-budget-plan :deep(.el-form-item__label) {
  display: block;
  padding: 0 0 6px;
  line-height: 20px;
  white-space: normal;
}

.budget-readonly-page #plan .metric-grid,
.contract-edit-page .contract-budget-plan .metric-grid,
.contract-detail-page .contract-budget-plan .metric-grid {
  grid-template-columns: 1fr;
  gap: 0;
}

.budget-readonly-page #plan .metric-grid > div,
.contract-edit-page .contract-budget-plan .metric-grid > div,
.contract-detail-page .contract-budget-plan .metric-grid > div {
  min-height: 42px;
  padding: 7px 0;
  border-bottom: 1px dashed #e8edf3;
  border-radius: 0;
  background: transparent;
  display: grid;
  grid-template-columns: minmax(130px, 1fr) auto;
  align-items: center;
}

.budget-readonly-page #plan .metric-grid > div.warning,
.contract-edit-page .contract-budget-plan .metric-grid > div.warning,
.contract-detail-page .contract-budget-plan .metric-grid > div.warning {
  background: transparent;
}

.budget-readonly-page #plan .metric-grid > div strong,
.contract-edit-page .contract-budget-plan .metric-grid > div strong,
.contract-detail-page .contract-budget-plan .metric-grid > div strong {
  font-size: 16px;
  text-align: right;
}

.contract-edit-page .contract-block h3 b {
  width: 24px !important;
  height: 24px !important;
  display: grid !important;
  place-items: center !important;
  flex: none;
  border-radius: 50% !important;
  background: #1687f8 !important;
  color: #fff !important;
  font: 700 12px/1 sans-serif !important;
}
.contract-edit-page .contract-block h3 b::before {
  display: none !important;
  content: none !important;
}
.contract-side-directory .flow-navigation-card {
  width: 100%;
  margin-bottom: 10px;
}
.contract-side-directory .flow-navigation-card .flow-control-toggle {
  min-height: 34px;
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 0 8px;
  color: #566575;
  font-size: 12px;
  font-weight: 600;
}
.contract-side-directory .flow-navigation-card .flow-control-toggle svg {
  width: 15px;
}

/* Contract content直接展示真实业务分组，不再增加空的“交易与金额”总标题。 */
.contract-info-block > .contract-content-subtitle,
.contract-detail-info > .contract-content-subtitle:first-of-type {
  display: none;
}
.contract-info-block > form > .el-row,
.contract-detail-info > form > .el-row {
  align-items: start;
}
.contract-info-block .primary-amount-field :deep(.el-form-item__label),
.contract-detail-info
  :deep(.el-form-item):has(.el-input__inner[value*="¥"])
  .el-form-item__label {
  color: #4e5d6c;
  font-weight: 600;
}
.contract-info-block .primary-amount-field :deep(.el-input__inner),
.contract-detail-info :deep(.el-input__inner[value*="¥"]) {
  color: #303b47;
  font-weight: 600;
}
.contract-detail-info
  .secondary-contract-info
  :deep(.el-collapse-item__header) {
  font-size: 0;
}
.contract-detail-info
  .secondary-contract-info
  :deep(.el-collapse-item__header)::before {
  content: "履约、用印与补充信息";
  color: #667685;
  font-size: 13px;
  font-weight: 600;
}
.contract-terms-fields {
  background: #fbfcfd;
}
.contract-terms-fields :deep(.el-form-item__label) {
  color: #687786;
}
.contract-approval-view .contract-detail-info {
  border-color: #e7d19f;
}
.contract-approval-view
  .contract-detail-info
  .primary-amount-field
  :deep(.el-input__inner),
.contract-approval-view .contract-approval-metrics strong {
  font-weight: 700;
}
.contract-detail-summary-header {
  position: relative;
  min-height: 0;
  display: block;
  padding: 14px 20px 12px;
}
.budget-unified-summary > .title-block { padding-right: 0; }
.budget-unified-summary .budget-summary-metrics { grid-template-columns: repeat(4, minmax(0, 1fr)); }
.budget-summary-metrics > div { flex-wrap: wrap; gap: 5px 10px; padding: 0 16px; }
.contract-detail-header-metrics .slow-sku-count,
.contract-approval-metrics .slow-sku-count { display: inline-flex; align-items: baseline; gap: 5px; padding: 4px 10px; border-radius: 6px; background: #f3f5f7; }
.contract-detail-header-metrics .slow-sku-count small,
.contract-approval-metrics .slow-sku-count small { font-size: 13px; font-weight: 400; }
.contract-detail-header-metrics .slow-sku-warning,
.contract-approval-metrics .slow-sku-warning { color: #ad6800; background: #fff7e6; }
.margin-rate-abnormal { color: #d92d20 !important; }
.metric-grid > div.warning strong,
.metric-grid > div.warning small { color: #d92d20; }
.margin-warning-tag {
  display: inline-flex;
  align-items: center;
  width: max-content;
  padding: 1px 6px;
  border: 1px solid #ffccc7;
  border-radius: 4px;
  color: #d92d20;
  background: #fff2f0;
  font-size: 12px;
  line-height: 18px;
  white-space: nowrap;
}
.budget-create-page .document-scroll > .section-card + .section-card { margin-top: 16px; }
.budget-create-page,
.budget-create-page > .document-layout,
.budget-create-page > .document-layout > .approval-page-main,
.budget-create-page > .document-layout > .approval-page-main > .document-scroll {
  background: #eef1f5;
}
.budget-file-list { display: grid; gap: 10px; min-width: 0; }
.budget-file-list .file-row { margin: 0; min-width: 0; }
.budget-file-list .file-row > div { flex: 1; min-width: 0; }
.budget-file-list .file-row b { white-space: normal; overflow-wrap: anywhere; }
.budget-file-list .file-row > svg, .budget-file-list .file-row > button { flex-shrink: 0; }
.flow-control-item { grid-template-columns: 25px minmax(0, 1fr) !important; }
@media (max-width: 1100px) {
  .budget-unified-summary .budget-summary-metrics { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px 0; }
}
.contract-detail-summary-header > .title-block {
  width: 100%;
  box-sizing: border-box;
  padding-right: 220px;
}
.contract-detail-header-metrics {
  position: static;
  min-height: 44px;
  margin-top: 10px;
  padding-top: 9px;
  border-top: 1px solid #e7ebf0;
  display: grid;
  grid-template-columns: repeat(3, minmax(180px, 260px));
  align-items: center;
}
.contract-detail-header-metrics > div {
  min-width: 0;
  padding: 0 22px;
  border-right: 1px solid #e4e8ed;
  display: flex;
  align-items: baseline;
  gap: 10px;
}
.contract-detail-header-metrics > div:first-child {
  padding-left: 0;
}
.contract-detail-header-metrics > div:last-child {
  border-right: 0;
}
.contract-detail-header-metrics span {
  color: #8793a0;
  font-size: 12px;
  white-space: nowrap;
}
.contract-detail-header-metrics strong {
  color: #303b47;
  font-size: 16px;
  font-weight: 600;
  white-space: nowrap;
}
.contract-detail-summary-header > .budget-create-header-actions,
.contract-approval-header.contract-detail-summary-header
  > .budget-create-header-actions {
  position: absolute;
  top: 18px;
  right: 20px;
}
.contract-approval-header.contract-detail-summary-header {
  min-height: 0;
  padding: 14px 20px 12px;
}
.budget-edit-page .edit-scope-panel {
  max-width: none;
  margin: 0 0 8px;
}

.contract-edit-page .contract-field-group-title,
.contract-detail-page .contract-field-group-title,
.order-contract-form .contract-field-group-title {
  margin: 2px 0 10px;
  padding: 8px 10px;
  border-left: 3px solid #1687f8;
  background: #f7faff;
  color: #354150;
  font-size: 14px;
  font-weight: 600;
}
.contract-edit-page .contract-mode-form-item :deep(.el-form-item__content) {
  display: block;
}
.contract-edit-page .contract-mode-cards {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}
.contract-edit-page .contract-mode-cards :deep(.el-radio) {
  box-sizing: border-box;
  height: auto;
  min-height: 68px;
  margin: 0;
  padding: 13px 14px;
  border: 1px solid #dfe5ec;
  border-radius: 5px;
  background: #fff;
  align-items: flex-start;
}
.contract-edit-page .contract-mode-cards :deep(.el-radio.is-checked) {
  border-color: #1687f8;
  background: #f3f8ff;
  box-shadow: 0 0 0 1px #1687f8 inset;
}
.contract-edit-page .contract-mode-cards :deep(.el-radio__label) {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 5px;
  white-space: normal;
}
.contract-edit-page .contract-mode-cards strong {
  color: #303944;
  font-size: 14px;
}
.contract-edit-page .contract-mode-cards span {
  color: #8793a0;
  font-size: 12px;
  line-height: 18px;
}
.order-edit-page {
  position: fixed;
  z-index: 910;
  top: 64px;
  right: 0;
  bottom: 0;
  left: 220px;
  background: #fff;
}
.order-edit-page > .document-header {
  box-sizing: border-box;
  min-height: 56px;
  padding: 9px 31px;
  border: 0;
  border-bottom: 1px solid #dfe6ef;
  border-radius: 0;
}
.order-edit-page > .document-header .eyebrow {
  display: none;
}
.order-edit-page > .document-header h1 {
  font-size: 18px;
}
.order-title-summary {
  display: grid;
  grid-template-columns: minmax(180px, 1.35fr) minmax(110px, 0.7fr) minmax(180px, 1.2fr) minmax(150px, 1fr) minmax(110px, 0.7fr);
  gap: 0;
  margin-top: 10px;
  overflow: hidden;
  border: 1px solid #dce5ef;
  border-radius: 5px;
  background: #fff;
}
.order-title-summary > div {
  min-width: 0;
  padding: 8px 14px;
  border-right: 1px solid #e7edf3;
}
.order-title-summary > div:last-child {
  border-right: 0;
}
.order-title-summary span {
  display: block;
  margin-bottom: 3px;
  color: #83909d;
  font-size: 12px;
}
.order-title-summary strong,
.order-title-summary b {
  display: block;
  overflow: hidden;
  color: #263442;
  font-size: 14px;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.order-title-summary strong {
  color: #1677d2;
  font-size: 17px;
}
.budget-detail-title-summary {
  display: grid;
  grid-template-columns: repeat(4, minmax(130px, 1fr));
  gap: 0;
  margin-top: 10px;
  overflow: hidden;
  border: 1px solid #dce5ef;
  border-radius: 5px;
  background: #fff;
}
.budget-detail-title-summary > div {
  min-width: 0;
  padding: 8px 14px;
  border-right: 1px solid #e7edf3;
}
.budget-detail-title-summary > div:last-child {
  border-right: 0;
}
.budget-detail-title-summary span {
  display: block;
  margin-bottom: 3px;
  color: #83909d;
  font-size: 12px;
}
.budget-detail-title-summary strong {
  color: #263442;
  font-size: 16px;
}
.budget-detail-title-summary strong.positive {
  color: #0f9f75;
}
.order-edit-page > .order-document-scroll {
  box-sizing: border-box;
  margin-right: 300px;
  padding: 8px 16px 24px;
  background: #fff;
}
.order-edit-page > .order-side-directory {
  top: 57px;
  width: 300px;
  padding: 10px 12px;
  background: #eef1f5;
  overflow: visible;
  transition: width 0.2s ease, padding 0.2s ease;
}
.order-edit-page.workbench-collapsed > .order-document-scroll {
  margin-right: 40px;
}
.order-edit-page.workbench-collapsed > .order-side-directory {
  width: 40px;
  padding: 0;
  background: #eef1f5;
}
.flow-module-control .workbench-boundary-toggle,
.contract-side-directory .workbench-boundary-toggle,
.contract-edit-page > .contract-side-directory > .workbench-boundary-toggle,
.contract-detail-page > .contract-side-directory > .workbench-boundary-toggle,
.order-edit-page > .order-side-directory > .workbench-boundary-toggle {
  position: absolute;
  z-index: 12;
  top: 12px;
  left: -14px;
  width: 28px;
  height: 32px;
  min-height: 32px;
  padding: 0;
  border: 1px solid #cfd9e5;
  border-radius: 16px;
  background: #fff;
  color: #1687f8;
  box-shadow: 0 2px 6px rgba(42, 67, 92, 0.12);
  cursor: pointer;
  display: grid;
  grid-template-columns: 1fr;
  place-items: center;
  margin: 0;
}
.flow-module-control .workbench-boundary-toggle span,
.contract-side-directory .workbench-boundary-toggle span {
  font-size: 22px;
  line-height: 28px;
}
.flow-module-control .workbench-boundary-toggle em,
.contract-side-directory .workbench-boundary-toggle em {
  position: absolute;
  top: -7px;
  right: -7px;
  min-width: 16px;
  height: 16px;
  padding: 0 3px;
  border-radius: 8px;
  background: #f39828;
  color: #fff;
  font-size: 10px;
  font-style: normal;
  line-height: 16px;
}
.order-side-directory.collapsed .workbench-boundary-toggle,
.contract-side-directory.collapsed .workbench-boundary-toggle,
.flow-module-control.collapsed .workbench-boundary-toggle {
  left: 6px;
}
.contract-edit-page.workbench-collapsed > .document-scroll,
.contract-detail-page.workbench-collapsed > .document-scroll {
  margin-right: 40px;
}
.contract-edit-page.workbench-collapsed > .contract-side-directory,
.contract-detail-page.workbench-collapsed > .contract-side-directory {
  width: 40px;
  padding: 0;
  background: #eef1f5;
  overflow: visible;
}
.contract-edit-page > .contract-side-directory,
.contract-detail-page > .contract-side-directory {
  overflow: visible;
}
.contract-detail-page.workbench-collapsed.contract-approval-view > .document-header {
  margin-right: 56px;
}
.contract-detail-page.workbench-collapsed .contract-approval-header .budget-create-header-actions {
  right: 64px;
}
.order-edit-page .section-card {
  box-sizing: border-box;
  width: 100%;
  max-width: none;
  margin: 0 0 8px;
  padding: 10px 14px;
  border-color: #cfe0f5;
  border-radius: 6px;
  box-shadow: none;
}
.order-edit-page .section-heading {
  min-height: 26px;
  margin-bottom: 8px;
  padding-bottom: 7px;
  gap: 10px;
}
.order-edit-page .section-heading .section-number {
  width: 22px !important;
  height: 22px !important;
  font-size: 12px !important;
}
.order-edit-page .section-heading h2 {
  font-size: 14px;
}
.order-document-scroll {
  display: flex;
  flex-direction: column;
}
.order-document-scroll #order-basic {
  order: 1;
}
.order-document-scroll #order-delivery {
  order: 2;
}
.order-document-scroll #order-goods {
  order: 3;
}
.order-document-scroll #order-contract-info {
  order: 4;
}
.order-document-scroll #order-saved-contract-info {
  order: 4;
}
.order-document-scroll #order-followup-documents {
  order: 5;
}
.order-document-scroll #order-customer-credit {
  order: 6;
}
.order-auto-task-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}
.order-auto-task-subsection .sale-order-auto-task {
  display: grid;
  grid-template-rows: auto 32px;
  justify-content: stretch;
  align-items: start;
  gap: 6px;
  min-height: 40px;
  padding: 4px 0;
  border: 0;
  border-radius: 0;
  background: transparent;
}
.order-auto-task-label {
  color: #7f8fa3;
  font-size: 14px;
  line-height: 20px;
}
@media (max-width: 1180px) {
  .order-auto-task-list {
    grid-template-columns: 1fr;
  }
}
.order-followup-summary {
  margin: -4px 0 12px;
  color: #7f8c98;
  font-size: 12px;
}
.order-auto-source-tip {
  margin: -6px 0 14px;
  color: #8a99aa;
  font-size: 12px;
  line-height: 1.6;
}
.order-derived-field-grid {
  margin-top: 2px;
}
.order-settlement-form {
  display: flex;
  flex-direction: column;
}
.order-settlement-heading {
  order: 1;
}
.order-settlement-grid {
  order: 2;
}
.order-fulfillment-heading {
  order: 3;
  margin-top: 8px;
}
.order-fulfillment-grid {
  order: 4;
}
.order-auto-task-subsection {
  order: 5;
  margin-top: 8px;
}
.order-document-scroll > .bottom-actions,
.order-document-scroll > .approval-operation-dock {
  order: 100;
}
.order-edit-page :deep(.el-form-item) {
  margin-bottom: 12px;
}
.order-edit-page :deep(.el-form-item__label) {
  display: block;
  padding: 0 0 6px;
  color: #5f6f80;
  font-size: 12px;
  padding-bottom: 6px;
  line-height: 20px;
}
.order-edit-page :deep(.el-input__wrapper),
.order-edit-page :deep(.el-select__wrapper),
.order-edit-page :deep(.el-input-number),
.order-edit-page :deep(.el-date-editor) {
  min-height: 32px;
}
.order-edit-page :deep(.el-input),
.order-edit-page :deep(.el-select),
.order-edit-page :deep(.el-cascader),
.order-edit-page :deep(.el-input-number),
.order-edit-page :deep(.el-date-editor) {
  width: 100%;
}
.order-edit-page .order-goods-section {
  border-color: #dfe6ee;
}
.order-goods-product-stack {
  display: grid;
  gap: 5px;
  min-width: 0;
  padding: 5px 0;
}
.order-goods-product-stack > div {
  display: flex;
  align-items: center;
  min-width: 0;
  gap: 7px;
  line-height: 20px;
}
.order-goods-product-stack small {
  flex: 0 0 54px;
  color: #8a98a8;
  font-size: 12px;
}
.order-goods-product-stack b,
.order-goods-product-stack span:not(.el-tag__content) {
  min-width: 0;
  overflow: hidden;
  color: #536578;
  font-weight: 400;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.order-goods-product-stack b {
  color: #33465a;
  font-weight: 600;
}
.order-goods-display-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-height: 38px;
  border: 1px solid #ebeef5;
  border-top: 0;
  background: #fafcff;
}
.order-goods-display-toggle span {
  color: #8a98a8;
  font-size: 12px;
}
.order-goods-column-panel > div:first-child {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: 12px;
}
.order-goods-column-panel p {
  margin: 7px 0 12px;
  color: #8795a5;
  font-size: 12px;
  line-height: 1.55;
}
.order-goods-column-panel :deep(.el-checkbox-group) {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 2px 10px;
}
.order-goods-column-panel :deep(.el-checkbox) {
  min-width: 0;
  margin-right: 0;
}
.order-goods-section :deep(.el-table__row > td) {
  height: 84px;
}
.order-edit-page .subsection-heading {
  box-sizing: border-box;
  min-height: 30px;
  margin: 16px 0 10px;
  padding: 4px 0 4px 10px;
  border: 0;
  border-left: 3px solid #9fc9f3;
  border-radius: 0;
  background: transparent;
  color: #44515f;
  font-size: 13px;
  font-weight: 600;
  line-height: 22px;
}
.order-field-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  column-gap: 16px;
}
.order-field-grid::before,
.order-field-grid::after {
  display: none;
}
.order-field-grid > [class*="el-col-"] {
  width: 100%;
  max-width: none !important;
  padding-right: 0 !important;
  padding-left: 0 !important;
  flex: none !important;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page)
  .section-heading + .subsection-heading,
.order-edit-page:not(.order-detail-page):not(.order-audit-page)
  .section-heading + .el-form .subsection-heading:first-child {
  margin-top: 8px;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page)
  .order-field-grid > [class*="el-col-"] {
  width: 100% !important;
  max-width: 100% !important;
  flex-basis: auto !important;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page)
  .order-field-grid :deep(.el-form-item),
.order-edit-page:not(.order-detail-page):not(.order-audit-page)
  .order-field-grid :deep(.el-form-item__content) {
  width: 100%;
}
.order-field-grid :deep(.el-form-item__content) {
  min-height: 32px;
  min-width: 0;
  align-items: center;
}
.order-field-grid :deep(.el-form-item__label) {
  box-sizing: border-box;
  min-height: 36px;
  display: flex;
  align-items: flex-end;
  padding-bottom: 6px;
  line-height: 18px;
}
.order-field-grid :deep(.el-switch) {
  min-height: 32px;
}
.field-assist-text {
  width: 100%;
  margin-top: 5px;
  color: #8795a3;
  font-size: 12px;
  line-height: 18px;
}
.linked-document-control {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 8px;
}
.linked-document-control :deep(.el-select) {
  flex: 1;
  min-width: 0;
}
.selected-document-link-control {
  box-sizing: border-box;
  width: 100%;
  min-height: 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 0 8px 0 11px;
  background: #fff;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
}
.selected-document-link-control:hover {
  border-color: #c0c4cc;
}
.document-link-button {
  min-width: 0;
  padding: 0;
  overflow: hidden;
  color: var(--el-color-primary);
  font: inherit;
  text-align: left;
  text-overflow: ellipsis;
  white-space: nowrap;
  background: transparent;
  border: 0;
  cursor: pointer;
}
.document-link-button:hover {
  color: var(--el-color-primary-light-3);
}
.selected-document-link-control > .el-button {
  flex: 0 0 auto;
  width: 20px;
  height: 20px;
  padding: 2px;
  color: #a8abb2;
}
.order-derived-link-control {
  box-sizing: border-box;
  width: 100%;
  min-height: 32px;
  display: flex;
  align-items: center;
  padding: 0 11px;
  border: 1px solid #dfe5ec;
  border-radius: 4px;
  background: #f6f8fb;
}
.order-derived-link-control:hover {
  border-color: #c8d2dc;
}
.order-derived-input :deep(.el-input__wrapper) {
  background: #f6f8fb;
  box-shadow: 0 0 0 1px #dfe5ec inset;
}
.order-derived-input :deep(.el-input__inner) {
  color: #5f6f80;
  cursor: default;
}
.selected-party-option-link {
  max-width: 100%;
  justify-content: flex-start;
  :deep(.el-link__inner) {
    display: block;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
}
.party-name-select :deep(.el-select__selected-item) {
  pointer-events: auto;
}
.contract-address-table-cell {
  width: 100%;
}
.contract-address-table-cell :deep(.el-form-item__content),
.contract-address-editor {
  width: 100%;
  min-width: 0;
}
.contract-address-toolbar {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 8px;
}
.contract-address-toolbar span {
  color: #8795a3;
  font-size: 12px;
}
.contract-address-table :deep(.el-table__header th) {
  background: #f5f7fa;
}
.contract-address-table :deep(.el-input__wrapper) {
  box-shadow: none;
}
.purchase-address-picker {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 8px;
}
.purchase-address-picker :deep(.el-input) {
  flex: 1;
  min-width: 0;
}
.order-contract-form .contract-mode-cards {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}
.order-contract-form .contract-mode-cards :deep(.el-radio) {
  box-sizing: border-box;
  height: auto;
  min-height: 68px;
  margin: 0;
  padding: 13px 14px;
  border: 1px solid #dfe5ec;
  border-radius: 5px;
  background: #fff;
  align-items: flex-start;
}
.order-contract-form .contract-mode-cards :deep(.el-radio__label) {
  display: grid;
  gap: 4px;
  white-space: normal;
}
.order-contract-form .contract-mode-cards :deep(.el-radio__label span) {
  color: #8793a0;
  font-size: 12px;
  font-weight: 400;
}
.order-readonly-value,
.order-result-value {
  box-sizing: border-box;
  width: 100%;
  min-height: 32px;
  padding: 6px 0;
  color: #303b47;
  line-height: 20px;
}
.order-readonly-value.link-value {
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  padding-top: 0;
  padding-bottom: 0;
  color: #1687f8;
  cursor: pointer;
}
.contract-document-link {
  min-height: 32px;
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  padding: 0;
  color: #1687f8;
  font-size: 13px;
  line-height: 20px;
}
.order-readonly-value.no-contract-value {
  color: #657485;
}
.order-readonly-value.emphasized-day-value {
  font-weight: 700;
}
.order-result-value {
  font-weight: 700;
  text-align: right;
}
.order-contract-form .order-result-value {
  text-align: left;
}
.order-edit-page :deep(.el-table th.el-table__cell) {
  background: #f7f9fb;
  color: #5f6e7c;
}
.order-edit-page :deep(.el-table .el-table__cell) {
  padding-top: 7px;
  padding-bottom: 7px;
}
.order-file-summary {
  box-sizing: border-box;
  min-height: 64px;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 14px;
  border: 1px solid #e3e8ee;
  border-radius: 4px;
  color: #344252;
}
.order-file-summary .el-icon {
  color: #1687f8;
}
.order-file-summary .el-link {
  margin-left: auto;
}
.order-edit-page .order-attachments-section {
  padding-bottom: 8px;
}
.order-attachments-stack {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 12px;
}
.order-edit-page .order-attachments-section :deep(.el-form-item) {
  margin-bottom: 4px;
}
.order-edit-page .order-attachments-section :deep(.el-textarea__inner) {
  min-height: 64px !important;
}
.order-edit-page .order-attachments-section :deep(.el-upload),
.order-edit-page .order-attachments-section :deep(.el-upload-dragger) {
  width: 100%;
}
.order-edit-page .order-attachments-section :deep(.el-upload-dragger) {
  box-sizing: border-box;
  height: 72px;
  padding: 8px 12px;
}
.order-edit-page .order-attachments-section :deep(.el-upload-dragger svg) {
  width: 20px;
  margin-bottom: 2px;
}
.order-edit-page .order-attachments-section :deep(.el-upload-dragger div),
.order-edit-page .order-attachments-section :deep(.el-upload-dragger small) {
  font-size: 12px;
  line-height: 18px;
}
.order-file-list {
  display: grid;
  gap: 8px;
}
.order-file-summary span {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.order-file-summary small {
  flex: none;
  color: #8a97a4;
}
.order-table-summary,
.goods-table-summary {
  min-height: 38px;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 26px;
  padding: 0 12px;
  border: 1px solid #ebeef2;
  border-top: 0;
  background: #fafbfc;
  color: #657485;
}
.order-table-summary strong,
.goods-table-summary strong {
  color: #26313c;
  font-size: 14px;
}
.order-overview-card {
  margin-bottom: 10px;
  padding: 12px;
  border: 1px solid #dfe5ec;
  border-radius: 5px;
  background: #fff;
}
.order-overview-card > div {
  display: flex;
  justify-content: space-between;
  margin-bottom: 7px;
}
.order-overview-card small {
  color: #98a3ad;
}
.order-overview-card p {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 0;
  padding: 8px 0;
  border-bottom: 1px dashed #e7ebef;
  color: #71808f;
}
.order-overview-card p:last-child {
  border-bottom: 0;
}
.order-overview-card strong {
  color: #27313a;
}
.order-side-directory .flow-control-item {
  grid-template-columns: 25px minmax(0, 1fr) auto;
}
.order-side-directory .flow-control-item em {
  font-size: 10px;
  font-style: normal;
  white-space: nowrap;
}
.order-side-directory .flow-control-item em.done {
  color: #13a884;
}
.order-side-directory .flow-control-item em.warning {
  color: #d98600;
}
.order-detail-page {
  background: #eef1f5;
}
.order-detail-page > .document-header {
  height: 144px;
  min-height: 144px;
  padding: 12px 33px;
}
.order-audit-page > .document-header {
  min-height: 144px;
  padding: 12px 33px;
}
.order-detail-page > .order-document-scroll {
  margin-right: 0;
}
.order-detail-page > .document-header .eyebrow {
  display: block;
}
.order-detail-page > .order-document-scroll {
  padding: 10px 16px 42px;
  background: #eef1f5;
}
.order-detail-page > .order-side-directory {
  top: 144px;
}
.order-detail-page .section-card {
  padding: 12px 16px 13px;
  border-color: #dce4ec;
  border-radius: 5px;
}
.order-detail-page .section-heading {
  min-height: 28px;
  margin-bottom: 10px;
  padding-bottom: 9px;
}
@media (max-width: 1500px) {
  .order-edit-page .section-card :deep(.el-row > .el-col-6) {
    max-width: 33.3333%;
    flex-basis: 33.3333%;
  }
  .order-title-summary {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
  .order-title-summary > div:nth-child(3) {
    border-right: 0;
  }
  .order-title-summary > div:nth-child(n + 4) {
    border-top: 1px solid #e7edf3;
  }
}
@media (max-width: 1180px) {
  .order-edit-page > .order-document-scroll {
    margin-right: 0;
  }
  .order-edit-page > .order-side-directory {
    display: none;
  }
  .contract-edit-page > .document-scroll,
  .contract-detail-page > .document-scroll {
    margin-right: 0;
  }
  .contract-edit-page > .contract-side-directory,
  .contract-detail-page > .contract-side-directory {
    display: none;
  }
  .order-edit-page .section-card :deep(.el-row > .el-col-6),
  .order-edit-page .section-card :deep(.el-row > .el-col-8),
  .order-edit-page .section-card :deep(.el-row > .el-col-12) {
    max-width: 50%;
    flex-basis: 50%;
  }
  .order-field-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
@media (max-width: 760px) {
  .order-edit-page .section-card :deep(.el-row > .el-col-6),
  .order-edit-page .section-card :deep(.el-row > .el-col-8),
  .order-edit-page .section-card :deep(.el-row > .el-col-12) {
    max-width: 100%;
    flex-basis: 100%;
  }
  .order-field-grid,
  .order-title-summary {
    grid-template-columns: minmax(0, 1fr);
  }
  .order-title-summary > div {
    border-top: 1px solid #e7edf3;
    border-right: 0;
  }
  .order-title-summary > div:first-child {
    border-top: 0;
  }
}

/* 详情页采用单层模块框 + 轻量文本字段，减少输入框式视觉噪音 */
.budget-readonly-page .section-card,
.contract-detail-page .section-card {
  border-color: #dce4ec;
  background: #fff;
}
.budget-readonly-page article :deep(.el-form-item),
.contract-detail-page article :deep(.el-form-item) {
  display: block;
  min-height: 44px;
  margin-bottom: 8px;
}
.budget-readonly-page article :deep(.el-form-item__label),
.contract-detail-page article :deep(.el-form-item__label) {
  display: block;
  padding: 0 0 4px;
  color: #748291;
  font-size: 12px;
  font-weight: 400;
  line-height: 18px;
}
.budget-readonly-page article :deep(.el-input__wrapper),
.budget-readonly-page article :deep(.el-select__wrapper),
.contract-detail-page article :deep(.el-input__wrapper),
.contract-detail-page article :deep(.el-select__wrapper) {
  min-height: 22px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent !important;
  box-shadow: none !important;
}
.budget-readonly-page article :deep(.el-input.is-disabled .el-input__inner),
.contract-detail-page article :deep(.el-input.is-disabled .el-input__inner),
.budget-readonly-page article :deep(.el-select__selected-item),
.contract-detail-page article :deep(.el-select__selected-item) {
  color: #2f3a45;
  font-size: 13px;
  font-weight: 500;
  -webkit-text-fill-color: #2f3a45;
}
.budget-readonly-page article :deep(.el-input__suffix),
.contract-detail-page article :deep(.el-input__suffix) {
  display: none;
}
.budget-readonly-page article :deep(.el-input-number),
.contract-detail-page article :deep(.el-input-number),
.budget-readonly-page article :deep(.el-date-editor),
.contract-detail-page article :deep(.el-date-editor) {
  width: 100% !important;
  min-height: 22px;
  border: 0;
  background: transparent !important;
  box-shadow: none !important;
}
.budget-readonly-page article :deep(.el-input-number .el-input__wrapper),
.contract-detail-page article :deep(.el-input-number .el-input__wrapper),
.budget-readonly-page article :deep(.el-date-editor .el-input__wrapper),
.contract-detail-page article :deep(.el-date-editor .el-input__wrapper) {
  min-height: 22px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
}
.budget-readonly-page article :deep(.el-input-number__decrease),
.budget-readonly-page article :deep(.el-input-number__increase),
.contract-detail-page article :deep(.el-input-number__decrease),
.contract-detail-page article :deep(.el-input-number__increase),
.budget-readonly-page article :deep(.el-date-editor .el-input__prefix),
.contract-detail-page article :deep(.el-date-editor .el-input__prefix) {
  display: none !important;
}
.budget-readonly-page article :deep(.el-input-number .el-input__inner),
.contract-detail-page article :deep(.el-input-number .el-input__inner),
.budget-readonly-page article :deep(.el-date-editor .el-input__inner),
.contract-detail-page article :deep(.el-date-editor .el-input__inner) {
  padding: 0 !important;
  color: #2f3a45 !important;
  font-size: 13px;
  font-weight: 500;
  text-align: left !important;
  -webkit-text-fill-color: #2f3a45 !important;
}
.budget-readonly-page article :deep(.el-switch.is-disabled),
.contract-detail-page article :deep(.el-switch.is-disabled) {
  opacity: 0.72;
}
.budget-readonly-page article :deep(.el-textarea__inner),
.contract-detail-page article :deep(.el-textarea__inner) {
  min-height: 44px !important;
  padding: 7px 9px;
  border: 1px solid #e5eaf0;
  background: #fafbfd;
  box-shadow: none;
}
.budget-readonly-page .readonly-link-field,
.contract-detail-page .readonly-link-field {
  min-height: 22px;
  padding: 0;
  border: 0;
  background: transparent;
}
.budget-readonly-page .detail-result,
.contract-detail-page .detail-result {
  min-height: 24px;
  display: flex;
  align-items: center;
  gap: 5px;
  color: #2f3a45;
  font-size: 13px;
  line-height: 24px;
}
.budget-readonly-page .detail-result strong,
.contract-detail-page .detail-result strong {
  color: #263442;
  font-size: 14px;
  font-weight: 600;
}
.budget-readonly-page .detail-result > span:not(.detail-date-mark),
.contract-detail-page .detail-result > span:not(.detail-date-mark) {
  color: #748291;
  font-size: 12px;
}
.budget-readonly-page .detail-date-mark,
.contract-detail-page .detail-date-mark {
  width: 17px;
  height: 17px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #b9c5d0;
  border-radius: 3px;
  color: #7a8997;
  font-size: 9px;
  line-height: 1;
}
.budget-readonly-page .detail-money strong,
.contract-detail-page .detail-money strong {
  font-variant-numeric: tabular-nums;
}
.budget-readonly-page .detail-term-result strong,
.contract-detail-page
  .contract-budget-plan
  :deep(.el-col-12:first-child .el-input__inner),
.contract-detail-page
  .contract-detail-info
  .secondary-contract-info
  :deep(.el-row > .el-col-8:nth-child(2) .el-input__inner) {
  color: #263442 !important;
  font-weight: 700 !important;
  -webkit-text-fill-color: #263442 !important;
}
.contract-detail-page
  .contract-budget-plan
  :deep(.el-col-12:first-child .el-form-item__label),
.contract-detail-page
  .contract-detail-info
  .secondary-contract-info
  :deep(.el-row > .el-col-8:nth-child(2) .el-form-item__label) {
  color: #526273;
  font-weight: 600;
}
.budget-readonly-page .section-heading,
.contract-detail-page .section-heading {
  margin-bottom: 12px;
  padding-bottom: 10px;
}
.contract-detail-page .contract-field-group-title {
  margin: 0 0 9px;
  padding: 5px 8px;
  background: #f7f9fb;
  font-size: 13px;
}
.contract-detail-page .secondary-contract-info {
  margin-top: 2px;
  border-top: 1px solid #edf0f3;
}
.contract-detail-page
  .document-scroll
  > .contract-readonly-section:first-child
  > .secondary-contract-info {
  display: none;
}
.contract-detail-page .contract-detail-info > :deep(.el-form) {
  margin-bottom: 4px;
}

/* 详情 / 审批统一为字段名在上、结果在下，与新建和编辑保持相同阅读顺序。 */
.budget-readonly-page #basic :deep(.el-form-item),
.contract-detail-page
  .document-scroll
  > .contract-readonly-section:first-child
  :deep(.el-form-item) {
  min-height: 48px;
  display: block;
  margin-bottom: 9px;
}
.budget-readonly-page #basic :deep(.el-form-item__label),
.contract-detail-page
  .document-scroll
  > .contract-readonly-section:first-child
  :deep(.el-form-item__label) {
  display: block;
  padding: 0 0 5px;
  color: #7a8794;
  line-height: 18px;
  white-space: normal;
}
.budget-readonly-page #basic :deep(.el-form-item__content),
.contract-detail-page
  .document-scroll
  > .contract-readonly-section:first-child
  :deep(.el-form-item__content) {
  display: block;
  min-width: 0;
  min-height: 24px;
  line-height: 24px;
}
.budget-readonly-page #basic :deep(.el-input__inner),
.budget-readonly-page #basic :deep(.el-select__selected-item),
.contract-detail-page
  .document-scroll
  > .contract-readonly-section:first-child
  :deep(.el-input__inner) {
  overflow: hidden;
  color: #2f3a45 !important;
  font-size: 13px;
  font-weight: 500;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.budget-readonly-page #basic .detail-result {
  min-height: 24px;
  line-height: 24px;
}
.budget-readonly-page .detail-entity-link,
.contract-detail-page .detail-entity-link {
  min-height: 24px;
  display: inline-flex;
  align-items: center;
  font-size: 13px;
  font-weight: 500;
  line-height: 24px;
}
.budget-readonly-page #basic .budget-subsection-title {
  margin: 5px 0 11px;
}
.budget-readonly-page #basic .transaction-title {
  margin-top: 9px;
}

.budget-readonly-page #plan :deep(.el-textarea__inner),
.contract-detail-page .contract-budget-plan :deep(.el-textarea__inner),
.contract-detail-page .secondary-contract-info :deep(.el-textarea__inner) {
  min-height: 42px !important;
  padding: 6px 10px;
  border: 0;
  border-left: 2px solid #dce8f4;
  border-radius: 0;
  background: #fafcfe !important;
  box-shadow: none !important;
}
.budget-readonly-page
  :deep(.el-form-item.is-required .el-form-item__label::before),
.contract-detail-page
  :deep(.el-form-item.is-required .el-form-item__label::before) {
  display: none;
}
.budget-readonly-page .section-card,
.contract-detail-page .section-card {
  box-shadow: none;
}
.budget-readonly-page :deep(.el-table th.el-table__cell),
.contract-detail-page :deep(.el-table th.el-table__cell) {
  background: #f7f9fb;
  color: #5f6e7c;
}
.budget-readonly-page :deep(.el-table .el-table__cell),
.contract-detail-page :deep(.el-table .el-table__cell) {
  padding-top: 7px;
  padding-bottom: 7px;
}

@media (max-width: 1380px) {
  .budget-readonly-page #basic :deep(.el-col-6),
  .budget-readonly-page #basic :deep(.el-col-8),
  .contract-detail-page
    .document-scroll
    > .contract-readonly-section:first-child
    :deep(.el-col-8) {
    max-width: 50%;
    flex-basis: 50%;
  }
}

/* 合同新建 / 编辑沿用预算单母版：相同模块密度、字段节奏和响应式列数。 */
.contract-edit-page .contract-block {
  padding: 10px 14px 8px;
  border-color: #cfe0f5;
  border-radius: 6px;
  background: #fff;
  box-shadow: none;
}
.contract-edit-page .contract-block > h3 {
  min-height: 26px;
  margin: 0 0 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid #edf0f3;
  color: #273442;
  font-size: 14px;
}
.contract-edit-page .contract-block > h3 b,
.contract-edit-page .association-context strong b {
  width: 22px;
  height: 22px;
  display: inline-grid;
  place-items: center;
  border-radius: 50%;
  background: #1687f8;
  color: #fff;
  font-size: 11px;
  line-height: 22px;
}
.contract-edit-page :deep(.el-form-item) {
  margin-bottom: 12px;
}
.contract-edit-page :deep(.el-form-item__label) {
  display: block;
  padding: 0 0 6px;
  color: #5f6f80;
  font-size: 12px;
  line-height: 20px;
}
.contract-edit-page
  .budget-reference-block
  :deep(.el-input.is-disabled .el-input__inner) {
  color: #657383;
  -webkit-text-fill-color: #657383;
}
.contract-edit-page .contract-prototype-content > .budget-reference-block > h3 {
  min-height: 24px;
  display: block;
  margin: 0 0 12px;
  padding: 0 0 9px;
  color: #4a5968;
  font-size: 0;
  line-height: 24px;
}
.contract-edit-page
  .contract-prototype-content
  > .budget-reference-block
  > h3::after {
  content: "预算基础信息";
  padding-left: 9px;
  border-left: 3px solid #9fc9f3;
  font-size: 13px;
  font-weight: 600;
}
.contract-edit-page
  .contract-prototype-content
  > .budget-reference-block
  > h3
  b {
  display: none !important;
}
.contract-edit-page .budget-basic-subtitle {
  min-height: 24px;
  margin: 0 0 12px;
  padding: 0 0 9px 9px;
  border-bottom: 1px solid #edf0f3;
  border-left: 3px solid #9fc9f3;
  color: #4a5968;
  font-size: 13px;
  font-weight: 600;
  line-height: 24px;
}
.contract-edit-page :deep(.el-table th.el-table__cell) {
  background: #f7f9fb;
  color: #5f6e7c;
}
.contract-edit-page :deep(.el-table .el-table__cell) {
  padding-top: 7px;
  padding-bottom: 7px;
}
@media (max-width: 1500px) {
  .contract-edit-page .contract-block :deep(.el-row > .el-col-8),
  .contract-detail-page .section-card :deep(.el-row > .el-col-8) {
    max-width: 33.3333%;
    flex-basis: 33.3333%;
  }
}
@media (max-width: 1180px) {
  .contract-edit-page .contract-block :deep(.el-row > .el-col-8),
  .contract-edit-page .contract-block :deep(.el-row > .el-col-12),
  .contract-detail-page .section-card :deep(.el-row > .el-col-8),
  .contract-detail-page .section-card :deep(.el-row > .el-col-12) {
    max-width: 50%;
    flex-basis: 50%;
  }
}

/* 一级模块下的二级标题统一：白底、浅蓝竖线、深色文字。 */
.budget-subsection-title,
.budget-create-page #plan .plan-form > h3,
.budget-readonly-page #plan .plan-form > h3,
.budget-create-page #plan .metrics > h3,
.budget-readonly-page #plan .metrics > h3,
.budget-create-page #attachments .attachment-column > h3,
.budget-readonly-page #attachments .attachment-column > h3,
.budget-create-page #attachments .note-column > h3,
.budget-readonly-page #attachments .note-column > h3,
.contract-content-subtitle,
.contract-subtitle,
.contract-edit-page .contract-field-group-title,
.contract-detail-page .contract-field-group-title,
.order-contract-form .contract-field-group-title,
.contract-edit-page .budget-basic-subtitle,
.single-task-heading {
  box-sizing: border-box;
  min-height: 30px;
  margin: 16px 0 10px;
  padding: 4px 0 4px 10px;
  border: 0;
  border-left: 3px solid #9fc9f3;
  border-radius: 0;
  background: transparent;
  color: #44515f;
  font-size: 13px;
  font-weight: 600;
  line-height: 22px;
}
.budget-create-page #plan .metrics > h3 small,
.budget-readonly-page #plan .metrics > h3 small,
.single-task-heading span {
  margin-left: 8px;
  color: #8a97a5;
  font-size: 12px;
  font-weight: 400;
}
.budget-create-page #plan .plan-form > h3,
.budget-readonly-page #plan .plan-form > h3,
.budget-create-page #plan .metrics > h3,
.budget-readonly-page #plan .metrics > h3 {
  margin-top: 2px;
}
.contract-readonly-section > .contract-content-subtitle {
  min-height: 30px;
  padding-right: 0;
  padding-left: 10px;
  border: 0;
  border-left: 3px solid #9fc9f3;
  background: transparent;
}
.contract-edit-page .related-budget-details :deep(.el-collapse-item__header),
.contract-detail-page .detail-budget-collapse :deep(.el-collapse-item__header),
.contract-detail-page
  .secondary-contract-info
  :deep(.el-collapse-item__header) {
  min-height: 38px;
  padding: 4px 10px;
  border: 0;
  border-left: 3px solid #9fc9f3;
  border-radius: 0;
  background: transparent;
  color: #44515f;
}
/* 父级标题使用完整色块，子级标题使用短蓝线，明确两级层次。 */
.contract-edit-page .related-budget-details :deep(.el-collapse-item__header),
.contract-detail-page .detail-budget-collapse :deep(.el-collapse-item__header) {
  min-height: 46px;
  padding: 0 14px;
  border-left: 0;
  border-radius: 4px;
  background: #f3f6f9;
  color: #344150;
  font-size: 15px;
  font-weight: 600;
}
.contract-edit-page .contract-budget-plan .contract-subtitle,
.contract-detail-page .contract-budget-plan .contract-subtitle {
  min-height: 28px;
  margin-bottom: 12px;
  padding: 3px 0 3px 10px;
  border-left: 3px solid #9fc9f3;
  border-bottom: 0;
  color: #44515f;
  font-size: 13px;
  line-height: 22px;
}
.approval-progress-table :deep(.parallel-group-row td) {
  background: #eef3f8 !important;
  font-weight: 600;
}
.approval-progress-table :deep(.cc-event-row td) {
  background: #fafbfc !important;
  color: #748292;
}
.approval-progress-table :deep(.parallel-child-row td:first-child) {
  padding-left: 26px;
}
.approval-progress-table :deep(.current-approval-row td) {
  background: #eef7ff !important;
}
.approval-progress-table :deep(.current-approval-row td:first-child) {
  border-left: 3px solid #1687f8;
}
.parallel-node-label {
  color: #667685;
  font-size: 12px;
  font-weight: 600;
}
.approval-event-name {
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 8px;
}
.approval-event-name strong {
  color: #344252;
  font-size: 13px;
}
.approval-event-name small {
  margin-left: 4px;
  color: #8492a1;
  font-size: 11px;
  font-weight: 400;
}
.approval-event-name.is-cc strong,
.cc-recipient,
.cc-event-result {
  color: #728091;
  font-size: 12px;
}
.approval-event-name.is-parallel-child {
  position: relative;
  padding-left: 18px;
}
.parallel-branch-line {
  position: absolute;
  top: -13px;
  bottom: -13px;
  left: 2px;
  width: 10px;
  border-left: 1px solid #b8c9da;
  border-bottom: 1px solid #b8c9da;
}
.approval-opinion-text {
  display: -webkit-box;
  overflow: hidden;
  color: #4d5a68;
  font-size: 12px;
  line-height: 18px;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
}
.approval-opinion-text.empty {
  color: #a1aab4;
}
.approval-opinion-text.reject {
  color: #d34b4b;
}
.approval-opinion-text.returned {
  color: #d97706;
}
.approval-comments-card {
  padding-bottom: 14px;
}
.approval-comment-stream {
  display: grid;
  gap: 0;
}
.approval-comment-item {
  display: flex;
  gap: 12px;
  padding: 14px 4px;
  border-bottom: 1px solid #edf1f5;
}
.approval-comment-item .comment-avatar {
  width: 34px;
  height: 34px;
  flex: none;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #e8f4ff;
  color: #1687f8;
  font-size: 13px;
  font-weight: 600;
}
.approval-comment-body {
  min-width: 0;
  flex: 1;
}
.approval-comment-meta {
  display: flex;
  align-items: center;
  gap: 8px;
}
.approval-comment-meta strong {
  color: #303c49;
  font-size: 13px;
}
.approval-comment-meta > span {
  margin-left: auto;
  color: #97a2ad;
  font-size: 12px;
}
.approval-comment-body > p {
  margin: 8px 0 5px;
  color: #4b5968;
  font-size: 13px;
  line-height: 20px;
}
.approval-comment-reply {
  margin: 8px 0 4px;
  padding: 9px 12px;
  border-left: 3px solid #b6d7f7;
  background: #f5f8fb;
  color: #627181;
  font-size: 12px;
  line-height: 18px;
}
.approval-comment-editor {
  margin-top: 14px;
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: end;
  gap: 10px;
}
.approval-comment-editor :deep(.el-textarea__inner) {
  min-height: 64px !important;
}
.contract-edit-page .contract-info-block > .contract-content-subtitle,
.contract-detail-page
  .contract-detail-info
  > .contract-content-subtitle:first-of-type {
  display: none;
}

/* 新建、编辑只保留底部操作；审批使用同一套可展开操作台。 */
.document-page .bottom-actions {
  position: sticky;
  z-index: 20;
  bottom: 0;
  min-height: 48px;
  box-sizing: border-box;
  margin-top: 10px;
  padding: 7px 16px;
  border: 1px solid #dfe6ee;
  border-radius: 6px 6px 0 0;
  background: rgba(255, 255, 255, 0.97);
  box-shadow: 0 -5px 16px rgba(42, 59, 76, 0.08);
  backdrop-filter: blur(6px);
}
.approval-operation-dock {
  position: relative;
  z-index: 24;
  bottom: auto;
  box-sizing: border-box;
  width: 100%;
  max-width: 1400px;
  margin: 10px auto 0;
  padding: 12px 18px;
  border: 1px solid #d9e3ee;
  border-radius: 6px 6px 0 0;
  background: rgba(255, 255, 255, 0.98);
  box-shadow: 0 -6px 18px rgba(42, 59, 76, 0.1);
  backdrop-filter: blur(6px);
}
.approval-page-main > .approval-operation-dock,
.approval-page-main > .bottom-actions {
  width: auto;
  max-width: none;
  max-height: 100%;
  flex: none;
  margin: 0 18px;
  overflow-y: auto;
}
.approval-page-main > .approval-operation-dock.compact {
  height: 112px;
  min-height: 0;
}
/* 审批页底栏贴住正文可视区底边，避免通用滚动容器的底部留白让操作栏显得靠前。 */
.document-page:has(.approval-operation-dock) .document-scroll,
.document-page:has(.approval-operation-dock) .order-document-scroll {
  padding-bottom: 0;
}
.contract-detail-page .approval-operation-dock {
  max-width: none;
}
.order-audit-page .section-card {
  pointer-events: none;
}
.order-audit-page .section-card :deep(.el-input__wrapper),
.order-audit-page .section-card :deep(.el-select__wrapper),
.order-audit-page .section-card :deep(.el-textarea__inner),
.order-audit-page .section-card :deep(.el-input-number) {
  background: #f5f7fa;
  box-shadow: 0 0 0 1px #e4e9ef inset;
}
.approval-dock-summary,
.approval-operation-title,
.approval-operation-actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}
.approval-dock-summary > div,
.approval-operation-title > div {
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 12px;
}
.approval-dock-summary span,
.approval-operation-title span {
  color: #8492a1;
  font-size: 12px;
}
.approval-dock-summary strong,
.approval-operation-title strong {
  color: #273444;
  font-size: 14px;
}
.approval-dock-summary small {
  padding-left: 12px;
  border-left: 1px solid #dce4ec;
  color: #718092;
}
.approval-operation-form {
  display: grid;
  gap: 12px;
}
.approval-operation-title {
  padding-bottom: 10px;
  border-bottom: 1px solid #edf1f5;
}
.approval-operation-fields {
  display: grid;
  grid-template-columns: 82px minmax(220px, 0.7fr) 82px minmax(160px, 0.5fr);
  align-items: center;
  gap: 10px 14px;
}
.approval-operation-fields > label {
  color: #647385;
  font-size: 13px;
}
.approval-operation-fields > label:last-of-type {
  align-self: start;
  padding-top: 8px;
}
.approval-operation-fields :deep(.el-textarea) {
  grid-column: 2 / -1;
}
.approval-operation-fields :deep(.el-textarea__inner) {
  min-height: 64px !important;
}
.approval-operation-actions {
  justify-content: flex-end;
}
.approval-operation-dock.compact {
  min-height: 112px;
  padding: 12px 18px 14px;
  border-color: #cfdce9;
  box-shadow: 0 -8px 24px rgba(36, 55, 75, 0.14);
}
.approval-compact-fields {
  display: grid;
  grid-template-columns: auto auto auto minmax(0, 1fr) 88px;
  grid-template-rows: 28px minmax(44px, auto);
  align-items: center;
  gap: 10px 18px;
}
.approval-compact-label {
  color: #465565;
  font-size: 15px;
  font-weight: 700;
  white-space: nowrap;
}
.approval-compact-fields :deep(.el-radio-group) {
  grid-column: 2;
  grid-row: 1;
}
.approval-compact-fields > :deep(.el-checkbox) {
  grid-column: 3;
  grid-row: 1;
}
.approval-compact-fields > :deep(.el-textarea) {
  grid-column: 1 / 5;
  grid-row: 2;
}
.approval-compact-fields > :deep(.el-button) {
  grid-column: 5;
  grid-row: 2;
  width: 88px;
}
.approval-compact-fields :deep(.el-radio-group) {
  flex-wrap: nowrap;
}
.approval-compact-fields :deep(.el-radio) {
  margin-right: 14px;
}
.approval-return-panel {
  margin-top: 6px;
  padding-top: 8px;
  border-top: 1px solid #e8edf3;
}
.approval-return-panel :deep(.el-table__cell) {
  padding-top: 3px;
  padding-bottom: 3px;
}
.approval-return-panel :deep(.el-table__header .el-table__cell) {
  padding-top: 4px;
  padding-bottom: 4px;
  background: #f5f7fa;
}
.approval-return-heading {
  margin-bottom: 5px;
  display: flex;
  align-items: center;
  gap: 12px;
  color: #4a5867;
}
.approval-return-heading strong,
.approval-return-reason label {
  color: #465565;
  font-size: 13px;
}
.approval-return-heading i,
.approval-return-reason i {
  margin-right: 4px;
  color: #f56c6c;
  font-style: normal;
}
.approval-return-heading span {
  color: #8794a2;
  font-size: 12px;
}
.approval-return-reason {
  margin-top: 6px;
  display: grid;
  grid-template-columns: 76px minmax(0, 1fr);
  align-items: start;
  gap: 10px;
}
.approval-return-reason label {
  padding-top: 6px;
}
.approval-return-reason :deep(.el-textarea__inner) {
  min-height: 32px !important;
  padding-top: 6px;
  padding-bottom: 6px;
}
.approval-return-actions {
  margin-top: 6px;
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
.approval-compact-fields :deep(.el-textarea__inner) {
  min-height: 44px !important;
  padding: 10px 12px;
  line-height: 22px;
  resize: none;
}
.approval-compact-fields :deep(.el-button) {
  min-height: 38px;
  padding-top: 8px;
  padding-bottom: 8px;
}
.approval-compact-fields :deep(.el-input__count) {
  display: none;
}
.approval-operation-dock.is-return-mode {
  height: auto;
  min-height: 0;
  max-height: min(420px, 70%);
  overflow-x: hidden;
  overflow-y: auto;
}
.approval-page-main > .approval-operation-dock.compact.is-return-mode {
  height: auto;
}
.approval-operation-dock.is-return-mode .approval-compact-fields {
  grid-template-rows: 28px;
}
.approval-operation-dock.is-return-mode .approval-return-panel {
  margin-top: 8px;
  padding-top: 10px;
}
/* 合同新建/编辑中的自动带出字段，沿用合同详情的轻量结果展示。 */
.contract-edit-page
  .contract-block
  :deep(.el-input.is-disabled .el-input__wrapper),
.contract-edit-page
  .contract-block
  :deep(.el-select .el-select__wrapper.is-disabled),
.contract-edit-page
  .budget-reference-block
  :deep(.el-input__wrapper) {
  min-height: 24px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent !important;
  box-shadow: none !important;
}
.contract-edit-page
  .contract-block
  :deep(.el-input.is-disabled .el-input__inner),
.contract-edit-page
  .budget-reference-block
  :deep(.el-input__inner) {
  overflow: hidden;
  padding: 0;
  color: #2f3a45 !important;
  font-size: 13px;
  font-weight: 500;
  line-height: 24px;
  text-overflow: ellipsis;
  white-space: nowrap;
  -webkit-text-fill-color: #2f3a45 !important;
}
.contract-edit-page
  .contract-block
  :deep(.el-input.is-disabled .el-input__inner::placeholder) {
  color: #8a96a2;
  font-weight: 400;
  -webkit-text-fill-color: #8a96a2;
}
.contract-edit-page .contract-block .readonly-link-field,
.contract-edit-page .budget-reference-block .readonly-link-field {
  min-height: 24px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  justify-content: flex-start;
  gap: 6px;
  font-size: 13px;
  line-height: 24px;
}
.contract-edit-page .contract-block .readonly-link-field svg {
  width: 12px;
  margin-left: 2px;
}
.contract-edit-page .contract-block .contract-readonly-value {
  min-height: 32px;
  display: flex;
  align-items: center;
  color: #2f3a45;
  font-size: 13px;
  font-weight: 500;
  line-height: 20px;
}
.business-tag-list {
  min-height: 32px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.business-tag-select :deep(.el-tag) {
  --el-tag-bg-color: var(--el-color-primary-light-9);
  --el-tag-border-color: var(--el-color-primary-light-7);
  --el-tag-text-color: var(--el-color-primary);
}
.contract-edit-page
  .contract-block
  :deep(.el-form-item:has(.el-input.is-disabled)) {
  min-height: 48px;
}
.contract-edit-page
  .contract-block
  :deep(.el-form-item:has(.el-input.is-disabled) .el-form-item__label),
.contract-edit-page
  .budget-reference-block
  :deep(.el-form-item__label) {
  padding-bottom: 5px;
  color: #5f6f80;
  font-size: 13px;
  font-weight: 400;
}
.contract-edit-page
  .contract-block
  :deep(.el-input:not(.is-disabled) .el-input__wrapper),
.contract-edit-page
  .contract-block
  :deep(.el-select:not(.is-disabled) .el-select__wrapper),
.contract-edit-page
  .contract-block
  :deep(.el-date-editor:not(.is-disabled) .el-input__wrapper),
.contract-edit-page
  .contract-block
  :deep(.el-input-number:not(.is-disabled)) {
  min-height: 32px;
  padding-right: 11px;
  padding-left: 11px;
  border-radius: 4px;
  background: #fff !important;
  box-shadow: 0 0 0 1px #dcdfe6 inset !important;
}
.contract-edit-page
  .contract-block
  :deep(.el-input:not(.is-disabled) .el-input__inner) {
  color: #303b47;
  font-size: 13px;
  font-weight: 400;
}

@media (max-width: 1250px) {
  .task-rail {
    width: 190px;
  }
  .split-panel {
    grid-template-columns: 1fr;
    .metrics {
      padding: 18px 0 0;
      border-left: 0;
      border-top: 1px solid #edf0f3;
    }
  }
  .attachment-layout {
    grid-template-columns: 1fr;
  }
  .approval-operation-fields {
    grid-template-columns: 76px 1fr;
  }
  .approval-operation-fields :deep(.el-textarea) {
    grid-column: 2;
  }
  .approval-compact-fields {
    grid-template-columns: auto minmax(0, 1fr) 78px;
    grid-template-rows: auto auto auto;
    gap: 8px 12px;
  }
  .approval-compact-label { grid-column: 1; grid-row: 1; display: block; }
  .approval-compact-fields :deep(.el-radio-group) { grid-column: 2 / 4; grid-row: 1; }
  .approval-compact-fields > :deep(.el-checkbox) { grid-column: 1; grid-row: 2; }
  .approval-compact-fields :deep(.el-textarea) {
    grid-column: 1 / 3;
    grid-row: 3;
  }
  .approval-return-reason {
    grid-template-columns: 1fr;
  }
  .approval-return-reason label {
    padding-top: 0;
  }
  .approval-compact-fields > .el-button {
    grid-column: 3;
    grid-row: 3;
  }
}

/* 合同共用母版：标题独占一行，正文与导航各占一列，避免依赖固定标题高度。 */
.document-page.contract-edit-page,
.document-page.contract-detail-page {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 300px;
  grid-template-rows: auto minmax(0, 1fr);
  background: #eef1f5;
}
.document-page.contract-edit-page.workbench-collapsed,
.document-page.contract-detail-page.workbench-collapsed { grid-template-columns: minmax(0, 1fr) 48px; }
.document-page.contract-edit-page > .document-header,
.document-page.contract-detail-page > .document-header {
  grid-column: 1 / -1; grid-row: 1; margin: 0; width: auto; min-width: 0; background: #fff;
}
.document-page.contract-edit-page > .document-scroll,
.document-page.contract-detail-page > .document-scroll,
.document-page.contract-detail-page > .approval-page-main {
  grid-column: 1; grid-row: 2; margin: 0; width: auto; min-height: 0; background: #eef1f5;
}
.document-page.contract-edit-page > .contract-side-directory,
.document-page.contract-detail-page > .contract-side-directory {
  position: relative; grid-column: 2; grid-row: 2; inset: auto;
  width: auto; min-height: 0; padding: 12px; background: #eef1f5; border: 0;
}
.contract-side-directory > .contract-side-scroll {
  height: 100%;
  min-height: 0;
  overflow-y: auto;
  overflow-x: hidden;
  padding-right: 3px;
  scrollbar-gutter: stable;
}
.contract-side-directory.collapsed > .contract-side-scroll { display: none; }
.document-page.contract-edit-page > .contract-side-directory.collapsed,
.document-page.contract-detail-page > .contract-side-directory.collapsed { width: auto; padding: 0; }
.contract-side-directory .flow-navigation-card,
.contract-side-directory .contract-key-indicators { max-height: 50vh; overflow-y: auto; }
.contract-key-indicators { margin-bottom: 12px; }
.contract-key-indicators > div { display: flex; justify-content: space-between; gap: 10px; padding: 10px 0; border-bottom: 1px solid #edf0f3; }
.contract-term-metric strong { color: #1677d2 !important; font-size: 17px !important; font-weight: 700 !important; }
.document-page.contract-detail-page .contract-term-chip,
.contract-key-indicators .contract-term-chip,
.document-page.order-detail-page .contract-term-chip,
.document-page.order-audit-page .contract-term-chip {
  display: inline-flex; align-items: baseline; gap: 3px; padding: 2px 7px;
  border: 1px solid #dbe8f5; border-radius: 4px; background: #f5f8fc;
}
.document-page.contract-detail-page .contract-term-chip b,
.contract-key-indicators .contract-term-chip b,
.document-page.order-detail-page .contract-term-chip b,
.document-page.order-audit-page .contract-term-chip b { color: #1677d2; font-size: 15px; font-weight: 700; }
.document-page.contract-detail-page .contract-term-chip small,
.contract-key-indicators .contract-term-chip small,
.document-page.order-detail-page .contract-term-chip small,
.document-page.order-audit-page .contract-term-chip small { color: #526170; font-size: 12px; font-weight: 400; }
:is(.document-page.budget-readonly-page, .document-page.contract-detail-page, .document-page.order-detail-page, .document-page.order-audit-page) .contract-detail-header-metrics,
:is(.document-page.budget-readonly-page, .document-page.contract-detail-page, .document-page.order-detail-page, .document-page.order-audit-page) .contract-approval-metrics { display: flex; flex-wrap: wrap; gap: 12px 0; width: auto; min-width: 0; }
:is(.document-page.budget-readonly-page, .document-page.contract-detail-page, .document-page.order-detail-page, .document-page.order-audit-page) .contract-detail-header-metrics > div,
:is(.document-page.budget-readonly-page, .document-page.contract-detail-page, .document-page.order-detail-page, .document-page.order-audit-page) .contract-approval-metrics > div { flex: 0 1 auto; min-width: 0; padding: 0 18px; }
.document-page.contract-detail-page .document-meta { flex-wrap: wrap; white-space: normal; }
.document-page.contract-detail-page .section-card { margin-bottom: 16px; }
.document-page.contract-edit-page .contract-prototype-content { display: flex; gap: 16px; }
.document-page.contract-edit-page .contract-prototype-content > .contract-block {
  order: initial; margin: 0; border: 1px solid #e1e7ed; border-radius: 6px; background: #fff; padding: 16px;
}
.document-page.contract-edit-page .contract-related-group > .contract-block,
.document-page.contract-edit-page .contract-main-group > .contract-block {
  margin: 0; padding: 0; max-width: none; width: 100%; border: 0; border-radius: 0; background: transparent; box-shadow: none;
}
.document-page.contract-edit-page .contract-related-group .related-budget-details { margin-top: 12px; }
.document-page.contract-edit-page .contract-main-group .contract-files-block,
.document-page.contract-detail-page .contract-nested-files { margin-top: 12px; padding-top: 0; border-top: 0; }
.source-budget-separated { display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr); gap: 24px; align-items: start; padding: 12px 0; }
.source-budget-separated > div { min-width: 0; }
.source-budget-separated .file-row { max-width: none; }
.source-budget-separated .file-row b,
.source-budget-separated .file-row span { white-space: normal; overflow-wrap: anywhere; }
.source-budget-separated .source-budget-note p { display: block; margin: 0; padding: 12px; background: #f7f9fb; color: #475569; line-height: 1.8; white-space: pre-wrap; overflow-wrap: anywhere; }
.contract-supplier-placeholder { color: #475569; line-height: 1.8; padding: 12px 0; }
@media (max-width: 1440px) {
  .document-page.contract-edit-page,
  .document-page.contract-detail-page { grid-template-columns: minmax(0, 1fr) 260px; }
}
@media (max-width: 1280px) {
  .document-page.contract-edit-page,
  .document-page.contract-detail-page { grid-template-columns: minmax(0, 1fr) 220px; }
}
@media (max-width: 1180px) {
  .document-page.contract-edit-page, .document-page.contract-detail-page,
  .document-page.contract-edit-page.workbench-collapsed,
  .document-page.contract-detail-page.workbench-collapsed { grid-template-columns: minmax(0, 1fr); }
  .source-budget-separated { grid-template-columns: minmax(0, 1fr); gap: 18px; }
}
@media (max-width: 760px) {
  .document-page.contract-edit-page, .document-page.contract-detail-page { grid-template-columns: minmax(0, 1fr); }
  .document-page.contract-edit-page > .contract-side-directory, .document-page.contract-detail-page > .contract-side-directory { display: none; }
  .document-page.contract-detail-page .contract-detail-summary-header > .title-block { padding-right: 0; }
  .document-page.contract-detail-page .budget-create-header-actions { position: static; margin-top: 10px; }
}

/* 详情与审批统一视觉：覆盖预算、合同及订单，只调整展示层级，不改变业务字段。 */
.budget-readonly-page,
.contract-detail-page,
.order-detail-page,
.order-audit-page {
  background: #eef2f6;
}
.document-page.order-audit-page {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 300px;
  grid-template-rows: auto minmax(0, 1fr);
}
.document-page.order-audit-page.workbench-collapsed {
  grid-template-columns: minmax(0, 1fr) 40px;
}
.document-page.order-detail-page {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 300px;
  grid-template-rows: auto minmax(0, 1fr);
}
.document-page.order-detail-page.workbench-collapsed {
  grid-template-columns: minmax(0, 1fr) 40px;
}
.document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 300px;
  grid-template-rows: minmax(0, 1fr);
  width: 100%;
}
.document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout:has(> .flow-module-control.collapsed) {
  grid-template-columns: minmax(0, 1fr) 48px;
}
.document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout > .approval-page-main {
  grid-column: 1;
  grid-row: 1;
  min-width: 0;
  min-height: 0;
}
.document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout > .flow-module-control {
  position: relative;
  grid-column: 2;
  grid-row: 1;
  inset: auto;
  width: auto;
  min-width: 0;
  min-height: 0;
  flex: none;
}
.document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout > .flow-module-control.collapsed {
  width: auto;
}
.document-page.budget-detail-view .section-card {
  box-sizing: border-box;
  width: 100%;
  max-width: none;
}
.budget-readonly-page > .document-header,
.contract-detail-page > .document-header,
.order-detail-page > .document-header,
.order-audit-page > .document-header {
  box-sizing: border-box;
  height: auto;
  min-height: 0;
  padding: 13px 36px 12px;
  border-bottom: 1px solid #dfe6ee;
  background: #fff;
  box-shadow: 0 1px 0 rgba(37, 55, 74, 0.03);
}
/* 详情／审批共用左侧内容轴：标题摘要与正文卡片内标题对齐。 */
.budget-readonly-page .document-scroll,
.contract-detail-page .document-scroll,
.order-detail-page .order-document-scroll,
.order-audit-page .order-document-scroll {
  padding-left: 18px;
  padding-right: 18px;
}
.document-page.order-detail-page > .document-header,
.document-page.order-audit-page > .document-header {
  grid-column: 1 / -1;
  grid-row: 1;
  justify-self: stretch;
  box-sizing: border-box;
  width: 100%;
  max-width: none;
  min-height: 174px;
  padding-top: 18px;
  overflow: visible;
}
.document-page.order-detail-page > .document-header > .title-block,
.document-page.order-audit-page > .document-header > .title-block {
  box-sizing: border-box;
  width: 100%;
  min-width: 0;
}
.budget-readonly-page .document-header .eyebrow,
.contract-detail-page .document-header .eyebrow,
.order-detail-page .document-header .eyebrow,
.order-audit-page .document-header .eyebrow {
  margin-bottom: 7px;
  color: #607286;
  font-size: 12px;
  line-height: 22px;
}
.budget-readonly-page .document-header h1,
.contract-detail-page .document-header h1,
.order-detail-page .document-header h1,
.order-audit-page .document-header h1 {
  color: #243447;
  font-size: 20px;
  line-height: 28px;
}
.contract-detail-page .document-header h1,
.contract-change-page .document-header h1 {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 9px;
}
.document-title-code {
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
.budget-readonly-page .document-meta,
.contract-detail-page .document-meta,
.order-detail-page .document-header > .title-block > p,
.order-audit-page .document-header > .title-block > p {
  color: #75869a;
  font-size: 12px;
  line-height: 20px;
}
.budget-readonly-page .document-scroll,
.contract-detail-page .document-scroll,
.order-detail-page .order-document-scroll,
.order-audit-page .order-document-scroll {
  padding: 14px 18px 48px;
  background: #eef2f6;
}
.budget-readonly-page .section-card,
.contract-detail-page .section-card,
.order-detail-page .section-card,
.order-audit-page .section-card {
  scroll-margin-top: 16px;
  margin-bottom: 14px;
  padding: 15px 18px;
  border: 1px solid #dde5ed;
  border-radius: 8px;
  background: #fff;
  box-shadow: 0 1px 2px rgba(32, 48, 66, 0.025);
  transition: border-color 0.18s ease, box-shadow 0.18s ease;
}
.budget-readonly-page .section-card:hover,
.contract-detail-page .section-card:hover,
.order-detail-page .section-card:hover,
.order-audit-page .section-card:hover {
  border-color: #cdd9e5;
  box-shadow: 0 3px 10px rgba(32, 48, 66, 0.045);
}
.budget-readonly-page .section-heading,
.contract-detail-page .section-heading,
.order-detail-page .section-heading,
.order-audit-page .section-heading {
  min-height: 30px;
  margin-bottom: 14px;
  padding-bottom: 11px;
  border-bottom-color: #e9eef3;
}
.budget-readonly-page .section-heading h2,
.contract-detail-page .section-heading h2,
.order-detail-page .section-heading h2,
.order-audit-page .section-heading h2 {
  color: #2d3e50;
  font-size: 15px;
  font-weight: 650;
}
.order-detail-page article :deep(.el-form-item),
.order-audit-page article :deep(.el-form-item) {
  display: block;
  min-height: 45px;
  margin-bottom: 9px;
}
.order-detail-page article :deep(.el-form-item__content),
.order-audit-page article :deep(.el-form-item__content) {
  display: flex;
  justify-content: flex-start;
  min-width: 0;
  line-height: 23px;
  text-align: left;
}
.order-detail-page article :deep(.el-form-item__label),
.order-audit-page article :deep(.el-form-item__label) {
  padding: 0 0 4px;
  color: #778696;
  font-size: 12px;
  line-height: 18px;
}
.order-detail-page article :deep(.el-form-item.is-required .el-form-item__label::before),
.order-audit-page article :deep(.el-form-item.is-required .el-form-item__label::before) {
  display: none;
}
.order-detail-page article :deep(.el-input__wrapper),
.order-detail-page article :deep(.el-select__wrapper),
.order-audit-page article :deep(.el-input__wrapper),
.order-audit-page article :deep(.el-select__wrapper) {
  min-height: 23px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent !important;
  box-shadow: none !important;
}
.order-detail-page article :deep(.el-input.is-disabled .el-input__inner),
.order-detail-page article :deep(.el-select__selected-item),
.order-audit-page article :deep(.el-input.is-disabled .el-input__inner),
.order-audit-page article :deep(.el-select__selected-item),
.order-detail-page .order-readonly-value,
.order-audit-page .order-readonly-value {
  color: #2f3d4c;
  font-size: 13px;
  font-weight: 500;
  -webkit-text-fill-color: #2f3d4c;
}
.order-detail-page article :deep(.el-input__suffix),
.order-audit-page article :deep(.el-input__suffix) {
  display: none;
}
.order-detail-page .subsection-heading,
.order-audit-page .subsection-heading {
  margin: 16px 0 10px;
  padding: 4px 0 4px 10px;
  border-left: 3px solid #9fc9f3;
  background: transparent;
  color: #4b5d70;
  font-size: 13px;
}
.order-detail-page .order-title-summary,
.order-audit-page .order-title-summary {
  grid-template-columns: repeat(5, minmax(0, 1fr));
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid #e7edf3;
}
.order-detail-page .order-title-summary > div,
.order-audit-page .order-title-summary > div {
  border-top: 0;
}
.order-detail-page .order-title-summary > div:nth-child(3),
.order-audit-page .order-title-summary > div:nth-child(3) {
  border-right: 1px solid #e7edf3;
}
.order-detail-page .order-title-summary > div:last-child,
.order-audit-page .order-title-summary > div:last-child {
  border-right: 0;
}
.order-detail-page .document-header h1,
.order-audit-page .document-header h1 {
  display: flex;
  align-items: center;
  gap: 9px;
}
.document-page.order-detail-page > .contract-detail-summary-header > .title-block,
.document-page.order-audit-page > .contract-detail-summary-header > .title-block {
  padding-right: 0;
}
.order-detail-page > .document-header .order-summary-eyebrow,
.order-audit-page > .document-header .order-summary-eyebrow {
  min-height: 26px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
  margin: 0 0 8px;
  line-height: 22px;
}
.order-summary-eyebrow > span {
  min-height: 22px;
  display: inline-flex;
  align-items: center;
  padding: 2px 7px;
  border: 0;
  border-radius: 3px;
  background: #edf5fd;
}
.document-page.contract-detail-page .document-header .eyebrow > span,
.document-page.order-detail-page .document-header .order-summary-eyebrow > span,
.document-page.order-audit-page .document-header .order-summary-eyebrow > span {
  min-height: 22px;
  padding: 0 10px;
  border: 0;
  border-right: 1px solid #dce4ec;
  border-radius: 0;
  background: transparent;
  color: #607286;
}
.document-page.contract-detail-page .document-header .eyebrow > span:first-child,
.document-page.order-detail-page .document-header .order-summary-eyebrow > span:first-child,
.document-page.order-audit-page .document-header .order-summary-eyebrow > span:first-child {
  padding-left: 0;
}
.document-page.contract-detail-page .document-header .eyebrow > span:last-child,
.document-page.order-detail-page .document-header .order-summary-eyebrow > span:last-child,
.document-page.order-audit-page .document-header .order-summary-eyebrow > span:last-child {
  border-right: 0;
}
.order-detail-page .order-detail-meta,
.order-audit-page .order-detail-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px 0;
  min-height: 24px;
  white-space: normal;
}
.order-detail-page .order-detail-meta > span,
.order-audit-page .order-detail-meta > span {
  min-height: 20px;
  display: inline-flex;
  align-items: center;
  margin-right: 18px;
  padding: 0 18px 0 0;
  border: 0;
}
.order-detail-page .order-detail-meta :deep(.el-link),
.order-audit-page .order-detail-meta :deep(.el-link) {
  height: 20px;
  line-height: 20px;
  vertical-align: middle;
}
.document-page.order-detail-page .contract-detail-header-metrics,
.document-page.order-audit-page .contract-approval-metrics {
  min-height: 44px;
  flex-wrap: nowrap;
  align-items: center;
  overflow-x: auto;
  overflow-y: hidden;
}
.document-page.order-detail-page .contract-detail-header-metrics > div:first-child,
.document-page.order-audit-page .contract-approval-metrics > div:first-child,
.document-page.budget-readonly-page .contract-detail-header-metrics > div:first-child,
.document-page.contract-detail-page .contract-detail-header-metrics > div:first-child,
.document-page.contract-detail-page .contract-approval-metrics > div:first-child {
  padding-left: 0;
}
.document-page.order-detail-page .contract-detail-header-metrics > div:last-child,
.document-page.order-audit-page .contract-approval-metrics > div:last-child {
  border-right: 0;
}
.document-page.order-detail-page .contract-detail-header-metrics .summary-plain-attribute strong {
  font-size: 13px;
  font-weight: 400;
}
.purchase-order-detail-template > .document-header { padding-top: 11px; padding-bottom: 9px; }
.purchase-order-detail-template .order-summary-eyebrow { margin-bottom: 5px; }
.purchase-order-detail-template .title-block h1 { margin-bottom: 6px; }
@media (max-width: 1180px) {
  .document-page.order-detail-page .contract-detail-header-metrics,
  .document-page.order-audit-page .contract-approval-metrics {
    flex-wrap: wrap;
    min-height: auto;
    overflow: visible;
  }
}
@media (max-width: 768px) {
  .budget-readonly-page > .document-header,
  .contract-detail-page > .document-header,
  .order-detail-page > .document-header,
  .order-audit-page > .document-header {
    padding-left: 18px;
    padding-right: 18px;
  }
}
.order-detail-page .order-detail-meta > span:first-child,
.order-audit-page .order-detail-meta > span:first-child {
  padding-left: 0;
}
.order-detail-page .order-detail-meta > span:last-child,
.order-audit-page .order-detail-meta > span:last-child {
  margin-right: 0;
  padding-right: 0;
}
.order-contract-summary {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px 0;
  min-width: 0;
  margin-top: 9px;
  padding-top: 9px;
  border-top: 1px solid #e7ebf0;
}
.supplier-order-code-summary {
  min-height: 32px;
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}
.supplier-order-code-summary > span {
  min-width: 0;
  overflow: hidden;
  color: #2f3d4c;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.supplier-order-code-summary > small {
  flex: none;
  padding: 1px 6px;
  border-radius: 10px;
  background: #f0f3f6;
  color: #75869a;
}
.supplier-order-code-tip { margin: 0 0 10px; color: #75869a; font-size: 13px; }
.related-business-heading { margin-top: 18px !important; }
.purchase-related-tabs :deep(.el-tabs__header) { margin-bottom: 12px; }
.purchase-related-tabs :deep(.el-tabs__item) { height: auto; min-height: 48px; padding-top: 7px; padding-bottom: 7px; line-height: 1.25; }
.purchase-progress-tab { display: flex; flex-direction: column; align-items: flex-start; gap: 4px; }
.purchase-progress-tab b { color: inherit; font-size: 13px; font-weight: 600; }
.purchase-progress-tab small { color: #8795a5; font-size: 12px; font-weight: 400; }
.purchase-related-tabs :deep(.el-tabs__item.is-active) .purchase-progress-tab small { color: #1687f8; }
.purchase-related-tabs :deep(.el-table) { width: 100%; }
.order-contract-summary > div {
  display: flex;
  flex: 0 1 auto;
  align-items: baseline;
  gap: 9px;
  min-width: 0;
  padding: 0 18px;
  border-right: 1px solid #e4e8ed;
}
.order-contract-summary > div:first-child { padding-left: 0; }
.order-contract-summary > div:last-child { border-right: 0; }
.order-contract-summary span {
  color: #7c8997;
  font-size: 12px;
  white-space: nowrap;
}
.order-contract-summary strong {
  color: #283848;
  font-size: 15px;
  font-weight: 650;
  white-space: nowrap;
}
.order-detail-page > .order-side-directory,
.order-audit-page > .order-side-directory {
  position: relative;
  grid-column: 2;
  grid-row: 2;
  inset: auto;
  width: auto;
  min-height: 0;
}
.document-page.order-detail-page > .order-document-scroll,
.document-page.order-audit-page > .order-document-scroll,
.document-page.order-detail-page > .approval-page-main,
.document-page.order-audit-page > .approval-page-main {
  grid-column: 1;
  grid-row: 2;
  min-height: 0;
  margin-right: 0;
}
.flow-navigation-card .flow-control-item,
.contract-side-directory .flow-control-item,
.order-side-directory .flow-control-item {
  position: relative;
  border-radius: 4px;
  transition: color 0.15s ease, background-color 0.15s ease;
}
.approval-progress-table :deep(.el-table__row) {
  transition: background-color 0.15s ease;
}
.approval-comments-card .approval-comment-item:last-child {
  border-bottom: 0;
}
.approval-operation-dock.compact {
  border-color: #d5e1ec;
  border-top: 2px solid #7db7ee;
  box-shadow: 0 -6px 20px rgba(35, 55, 75, 0.1);
}
.order-audit-page .section-card {
  pointer-events: auto;
}
@media (max-width: 1180px) {
  .document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout {
    grid-template-columns: minmax(0, 1fr);
  }
  .document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout > .flow-module-control {
    display: none;
  }
  .document-page.order-audit-page,
  .document-page.order-audit-page.workbench-collapsed,
  .document-page.order-detail-page,
  .document-page.order-detail-page.workbench-collapsed { grid-template-columns: minmax(0, 1fr); }
  .document-page.order-detail-page > .order-side-directory,
  .document-page.order-audit-page > .order-side-directory { display: none; }
  .budget-readonly-page .document-scroll,
  .contract-detail-page .document-scroll,
  .order-detail-page .order-document-scroll,
  .order-audit-page .order-document-scroll { padding: 12px 14px 46px; }
  .document-page:has(.approval-operation-dock) .document-scroll,
  .document-page:has(.approval-operation-dock) .order-document-scroll { padding-bottom: 0; }
}
@media (min-width: 1181px) and (max-width: 1440px) {
  .document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout {
    grid-template-columns: minmax(0, 1fr) 260px;
  }
  .document-page.order-audit-page,
  .document-page.order-detail-page { grid-template-columns: minmax(0, 1fr) 260px; }
}
@media (min-width: 1181px) and (max-width: 1280px) {
  .document-page:is(.budget-detail-view, .budget-approval-view) > .document-layout {
    grid-template-columns: minmax(0, 1fr) 220px;
  }
  .document-page.order-audit-page,
  .document-page.order-detail-page { grid-template-columns: minmax(0, 1fr) 220px; }
}

/* 新建销售订单：沿用新建预算/合同的白色标题区和等高字段网格。 */
.order-edit-page:not(.order-detail-page):not(.order-audit-page) {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 300px;
  grid-template-rows: auto minmax(0, 1fr);
  background: #eef1f5;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page).workbench-collapsed {
  grid-template-columns: minmax(0, 1fr) 40px;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page) > .document-header {
  position: relative;
  z-index: 1;
  grid-column: 1 / -1;
  grid-row: 1;
  width: auto;
  min-width: 0;
  min-height: 56px;
  margin: 0;
  padding: 9px 18px;
  background: #fff !important;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page) > .order-document-scroll {
  grid-column: 1;
  grid-row: 2;
  min-height: 0;
  margin-right: 0;
  padding: 14px 16px 28px;
  background: #eef1f5;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page) > .order-side-directory {
  position: relative;
  grid-column: 2;
  grid-row: 2;
  inset: auto;
  width: auto;
  min-height: 0;
  padding: 12px;
  background: #eef1f5;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page).workbench-collapsed > .order-side-directory {
  width: auto;
  padding: 0;
}
.order-edit-page:not(.order-detail-page):not(.order-audit-page) .section-card {
  margin-bottom: 14px;
  border-color: #dce4ec;
  background: #fff;
}
.order-edit-page .order-settlement-grid {
  grid-template-columns: repeat(4, minmax(0, 1fr));
  align-items: start;
}
.order-edit-page .order-settlement-grid :deep(.el-form-item) {
  display: grid;
  grid-template-rows: 42px 34px;
  margin-bottom: 0;
}
.order-edit-page .order-settlement-grid :deep(.el-form-item__label) {
  box-sizing: border-box;
  min-height: 42px;
  display: flex;
  align-items: flex-end;
  padding: 0 0 7px;
  line-height: 17px;
}
.order-edit-page .order-settlement-grid :deep(.el-form-item__content) {
  min-height: 34px;
  align-items: center;
}
.order-edit-page .order-settlement-grid .order-result-value {
  min-height: 34px;
  padding: 7px 0;
  text-align: left;
}
.order-edit-page .order-money-input :deep(.el-input__inner) {
  text-align: left;
}
.order-detail-page .document-field-link,
.order-audit-page .document-field-link {
  color: #1687f8;
  font-size: 13px;
  font-weight: 500;
  -webkit-text-fill-color: #1687f8;
}
.order-detail-page .document-field-link:hover,
.order-audit-page .document-field-link:hover {
  color: #1687f8;
}
.order-edit-page .order-support-field-grid {
  margin-top: 18px;
}
.order-edit-page .order-support-field-grid > .order-support-note-col {
  grid-column: span 3;
}
.order-attachment-field-content {
  width: 100%;
}
.order-attachment-value-row {
  display: flex;
  align-items: center;
  min-height: 32px;
}
.order-attachment-value-row :deep(.el-button) {
  height: 32px;
  padding: 6px 0;
  font-size: 13px;
  line-height: 20px;
}
.order-edit-page .order-support-field-grid :deep(.el-upload-dragger) {
  height: 132px;
  padding: 29px 16px;
}
.order-edit-page .order-support-field-grid :deep(.el-textarea__inner) {
  min-height: 88px !important;
}
.order-edit-page .order-support-field-grid .inline-attachment-upload {
  display: block;
  width: 100%;
}
.order-edit-page .order-support-field-grid .inline-upload-row {
  margin-bottom: 10px;
}
.order-edit-page .order-support-field-grid :deep(.el-upload-list) {
  margin: 0;
}
.order-edit-page .order-support-field-grid :deep(.el-upload-list__item) {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  width: fit-content;
  max-width: 100%;
  min-height: 32px;
  margin: 0;
  padding: 0 4px 0 0;
}
.order-edit-page .order-support-field-grid :deep(.el-upload-list__item-name) {
  flex: 0 1 auto;
  max-width: 520px;
  margin: 0;
  padding-right: 2px;
}
.order-edit-page .order-support-field-grid :deep(.el-upload-list__item-status-label) {
  position: static;
  flex: none;
  margin-left: 6px;
}
.order-edit-page .order-support-field-grid :deep(.el-upload-list__item .el-icon--close) {
  position: static;
  flex: none;
  margin-left: 8px;
}
@media (max-width: 1360px) {
  .order-edit-page .order-settlement-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    row-gap: 12px;
  }
}
@media (max-width: 1180px) {
  .order-edit-page .order-support-field-grid > .order-support-note-col {
    grid-column: span 1;
  }
}
@media (max-width: 760px) {
  .order-edit-page .order-support-field-grid > .order-support-note-col {
    grid-column: 1 / -1;
  }
}

/* 关联预算详情：紧凑摘要栏 + 卡片内展开，保留原预算字段结构。 */
.contract-edit-page .related-budget-details {
  margin-top: 4px;
  padding: 0;
  border: 0;
  background: transparent;
}
.budget-detail-accordion :deep(.el-collapse-item) {
  margin-bottom: 8px;
  overflow: hidden;
  border: 1px solid #dfe6ee;
  border-radius: 6px;
  background: #fff;
  transition: border-color 0.16s ease, box-shadow 0.16s ease;
}
.budget-detail-accordion :deep(.el-collapse-item:hover) {
  border-color: #b9d6f2;
}
.budget-detail-accordion :deep(.el-collapse-item.is-active) {
  border-color: #a9cdef;
  box-shadow: 0 2px 8px rgba(39, 82, 124, 0.06);
}
.contract-edit-page .budget-detail-accordion :deep(.el-collapse-item__header),
.contract-detail-page .budget-detail-accordion :deep(.el-collapse-item__header),
.order-edit-page .budget-detail-accordion :deep(.el-collapse-item__header) {
  min-height: 44px;
  padding: 0 14px;
  border: 0;
  background: #f8fafc;
  line-height: 44px;
}
.contract-edit-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header),
.contract-detail-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header),
.order-edit-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  border-bottom: 1px solid #e7edf3;
  background: #f3f8fd;
}
.budget-detail-accordion :deep(.el-collapse-item__arrow) {
  margin-left: 12px;
  color: #6f8193;
  font-size: 14px;
}
.budget-detail-accordion .related-budget-collapse-title {
  flex: 1;
  justify-content: space-between;
  gap: 18px;
}
.budget-detail-accordion .related-budget-collapse-title strong {
  color: #33465a;
  font-size: 13px;
  font-weight: 650;
}
.budget-detail-accordion .related-budget-collapse-title span {
  overflow: hidden;
  color: #8492a2;
  font-size: 12px;
  font-weight: 400;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.contract-edit-page .budget-detail-accordion :deep(.el-collapse-item__content),
.contract-detail-page .budget-detail-accordion :deep(.el-collapse-item__content),
.order-edit-page .budget-detail-accordion :deep(.el-collapse-item__content) {
  padding: 14px 14px 10px;
}

/* 折叠标题沿用页面二级标题语言：白底、左侧短蓝线，不使用独立卡片色块。 */
.budget-detail-accordion :deep(.el-collapse-item),
.budget-detail-accordion :deep(.el-collapse-item:hover),
.budget-detail-accordion :deep(.el-collapse-item.is-active) {
  overflow: visible;
  border: 0;
  border-radius: 0;
  background: transparent;
  box-shadow: none;
}
.contract-edit-page .budget-detail-accordion :deep(.el-collapse-item__header),
.contract-detail-page .budget-detail-accordion :deep(.el-collapse-item__header),
.order-edit-page .budget-detail-accordion :deep(.el-collapse-item__header),
.contract-edit-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header),
.contract-detail-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header),
.order-edit-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  position: relative;
  min-height: 40px;
  padding: 0 10px 0 14px;
  border: 0;
  border-bottom: 1px solid #edf1f5;
  border-radius: 0;
  background: transparent;
  line-height: 40px;
}
.contract-edit-page .budget-detail-accordion :deep(.el-collapse-item__header::before),
.contract-detail-page .budget-detail-accordion :deep(.el-collapse-item__header::before),
.order-edit-page .budget-detail-accordion :deep(.el-collapse-item__header::before) {
  position: absolute;
  top: 7px;
  bottom: 7px;
  left: 0;
  width: 3px;
  background: #9fc9f3;
  content: "";
}
.budget-detail-accordion .related-budget-collapse-title {
  justify-content: flex-start;
}
.budget-detail-accordion .related-budget-collapse-title strong {
  font-size: 13px;
}
.budget-detail-accordion .related-budget-collapse-title span {
  margin-left: 4px;
}
.contract-edit-page .budget-detail-accordion :deep(.el-collapse-item__content),
.contract-detail-page .budget-detail-accordion :deep(.el-collapse-item__content),
.order-edit-page .budget-detail-accordion :deep(.el-collapse-item__content) {
  padding: 12px 0 8px 14px;
}
.budget-detail-accordion .budget-disclosure-title {
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 12px;
}
.contract-edit-page .budget-detail-accordion :deep(.budget-disclosure-item > .el-collapse-item__header),
.contract-detail-page .budget-detail-accordion :deep(.budget-disclosure-item > .el-collapse-item__header),
.order-edit-page .budget-detail-accordion :deep(.budget-disclosure-item > .el-collapse-item__header) {
  padding-left: 0;
}
.budget-detail-accordion :deep(.budget-disclosure-item > .el-collapse-item__header::before) {
  display: none;
}
.budget-detail-accordion .budget-disclosure-title > span {
  flex: none;
  color: #1677d2;
  font-size: 13px;
  font-weight: 500;
}
.budget-detail-accordion .budget-disclosure-title > small {
  overflow: hidden;
  color: #8a97a5;
  font-size: 12px;
  font-weight: 400;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.contract-edit-page .budget-detail-accordion .contract-budget-plan .contract-subtitle,
.contract-detail-page .budget-detail-accordion .contract-budget-plan .contract-subtitle,
.order-edit-page .budget-detail-accordion .contract-budget-plan .contract-subtitle {
  min-height: 24px;
  margin: 0 0 10px;
  padding: 0 0 6px;
  border: 0;
  border-bottom: 1px solid #edf1f5;
  color: #697887;
  font-size: 12px;
  font-weight: 600;
  line-height: 18px;
}
.budget-detail-accordion .contract-budget-plan > div:first-child > .contract-subtitle::after {
  display: none;
}
.linked-budget-key-summary,
.linked-budget-summary {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 0;
  margin: 4px 0 10px;
  padding: 10px 0;
  border-top: 1px solid #edf1f5;
  border-bottom: 1px solid #edf1f5;
}
.linked-budget-summary.contract-budget-title-summary {
  grid-template-columns: repeat(6, minmax(0, 1fr));
}
.contract-source-order-panel {
  margin-top: 4px;
  padding: 0 14px 8px;
  border: 1px solid #e6ebf2;
  border-radius: 4px;
}
.contract-source-order-heading {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 0 10px;
  border-bottom: 1px solid #edf1f5;
}
.contract-source-order-heading strong {
  color: #2f3d4c;
  font-size: 14px;
}
.contract-source-order-heading span {
  color: #8a99a8;
  font-size: 12px;
}
.contract-source-order-summary {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  padding: 12px 0;
  border-bottom: 1px solid #edf1f5;
}
.contract-source-order-summary > div {
  min-width: 0;
  padding: 0 12px;
  border-right: 1px solid #edf1f5;
}
.contract-source-order-summary > div:first-child {
  padding-left: 0;
}
.contract-source-order-summary > div:last-child {
  border-right: 0;
}
.contract-source-order-summary span,
.contract-source-order-summary strong {
  display: block;
}
.contract-source-order-summary span {
  margin-bottom: 6px;
  color: #7b8b9d;
  font-size: 12px;
}
.contract-source-order-summary strong {
  color: #2f3d4c;
}
.contract-source-order-collapse {
  border: 0;
}
.contract-source-order-collapse :deep(.el-collapse-item__header) {
  height: 42px;
  border-bottom: 0;
  color: #409eff;
}
.contract-source-order-collapse :deep(.el-collapse-item__wrap) {
  border-bottom: 0;
}
.contract-source-order-collapse-title {
  display: flex;
  align-items: center;
  gap: 12px;
}
.contract-source-order-collapse-title small {
  color: #98a5b3;
  font-weight: 400;
}
.contract-source-order-group-title {
  margin: 2px 0 10px;
  padding: 0 0 6px;
  border-bottom: 1px solid #edf1f5;
  color: #5f6f80;
  font-size: 13px;
}
.contract-source-order-descriptions {
  padding: 0 0 8px;
}
.contract-source-order-descriptions :deep(.el-descriptions__label) {
  color: #7b8b9d;
}
.contract-source-order-descriptions :deep(.el-descriptions__content) {
  color: #2f3d4c;
}
.linked-budget-key-summary {
  grid-template-columns: repeat(4, minmax(0, 1fr));
}
.linked-budget-key-summary > div,
.linked-budget-summary > div {
  min-width: 0;
  padding: 0 14px;
  border-right: 1px solid #edf1f5;
}
.linked-budget-key-summary > div:first-child,
.linked-budget-summary > div:first-child {
  padding-left: 0;
}
.linked-budget-key-summary > div:last-child,
.linked-budget-summary > div:last-child {
  border-right: 0;
}
.linked-budget-key-summary span,
.linked-budget-summary span,
.embedded-budget-basic-grid span {
  display: block;
  margin-bottom: 6px;
  color: #7b8b9d;
  font-size: 12px;
}
.linked-budget-key-summary strong,
.linked-budget-summary strong,
.embedded-budget-basic-grid strong {
  color: #2f3d4c;
  font-size: 13px;
  font-weight: 600;
}
.linked-budget-section > .subsection-heading {
  margin-top: 14px;
}
.embedded-budget-group-title {
  margin: 14px 0 10px;
  padding-bottom: 7px;
  border-bottom: 1px solid #edf1f5;
  color: #667789;
  font-size: 12px;
  font-weight: 600;
}
.embedded-budget-group-title:first-of-type {
  margin-top: 0;
}
.embedded-budget-basic-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 14px 20px;
}
.embedded-budget-attachments {
  margin-top: 14px;
  padding-top: 12px;
  border-top: 1px dashed #edf1f5;
}
.embedded-budget-attachments h5 {
  margin: 0 0 10px;
  color: #667789;
  font-size: 12px;
  font-weight: 600;
}
.linked-budget-summary.embedded {
  grid-template-columns: repeat(4, minmax(0, 1fr));
  margin-top: 0;
}
.embedded-budget-note {
  margin-top: 10px;
  padding: 9px 12px;
  border-radius: 4px;
  background: #f7f9fb;
  color: #68798a;
  font-size: 12px;
}
@media (max-width: 1180px) {
  .linked-budget-summary,
  .linked-budget-summary.contract-budget-title-summary,
  .linked-budget-key-summary,
  .linked-budget-summary.embedded,
  .embedded-budget-basic-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

/* 预算、合同、订单共用一级模块节奏：模块间距统一为 16px，避免历史样式叠加。 */
:is(.budget-create-page, .budget-edit-page, .budget-readonly-page)
  .document-scroll > .section-card,
:is(.contract-detail-page, .order-edit-page, .order-detail-page, .order-audit-page)
  > .document-scroll > .section-card {
  margin-top: 0;
  margin-bottom: 16px;
}
.document-page.contract-edit-page .contract-prototype-content {
  row-gap: 16px;
}
.document-page.contract-edit-page .contract-prototype-content > .contract-block {
  margin-top: 0;
  margin-bottom: 0;
}
.document-page.contract-edit-page .contract-related-group > .contract-block,
.document-page.contract-edit-page .contract-main-group > .contract-block {
  margin-bottom: 0;
}

/* 合同信息内部节奏：消除旧二级标题 28px 上边距造成的大段空白。 */
.contract-edit-page .contract-info-block .contract-field-group-title,
.contract-detail-page .contract-detail-info .contract-field-group-title,
.order-edit-page .order-contract-form .contract-field-group-title {
  min-height: 28px;
  margin: 12px 0 8px;
  padding: 3px 0 3px 10px;
  background: transparent;
  line-height: 22px;
}
.contract-edit-page .contract-info-block .el-row > .contract-field-group-title:first-child,
.contract-detail-page .contract-detail-info .el-row > .contract-field-group-title:first-child,
.order-edit-page .order-contract-form > .contract-field-group-title:first-child {
  margin-top: 6px;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  column-gap: 22px;
  row-gap: 0;
  margin: 0 !important;
}
.contract-detail-page .contract-detail-info {
  display: flex;
  flex-direction: column;
}
.contract-detail-page .contract-detail-info > .contract-nested-files {
  order: 1;
}
.contract-detail-page .contract-detail-info > .contract-info-disclosure {
  order: 2;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .el-col {
  grid-column: span 3;
  width: auto;
  max-width: none;
  padding: 0 !important;
  flex: none;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-field-group-title {
  grid-column: 1 / -1;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-detail-settlement-field {
  grid-column: span 3;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-detail-delivery-grid {
  grid-column: 1 / -1;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-field-group-title {
  margin-top: 8px;
  margin-bottom: 4px;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-field-group-title:first-child {
  margin-top: 2px;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid :deep(.el-form-item) {
  margin-bottom: 10px;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid :deep(.el-form-item__label) {
  margin-bottom: 3px;
  padding-bottom: 0;
  line-height: 20px;
}

/* 预算修改预览与合同变更：沿用原型一页面母版，只调整前端信息组织。 */
.contract-change-page {
  position: fixed;
  z-index: 930;
  top: 64px;
  right: 0;
  bottom: 0;
  left: 220px;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 300px;
  grid-template-rows: auto minmax(0, 1fr);
  background: #eef1f5;
}
.contract-change-page > .document-header {
  grid-column: 1 / -1;
  grid-row: 1;
  box-sizing: border-box;
  width: 100%;
  min-height: 72px;
  margin: 0;
  padding: 12px 24px;
  border: 0;
  border-bottom: 1px solid #dfe6ef;
  border-radius: 0;
  background: #fff;
}
:global(.budget-change-preview-dialog) {
  max-width: calc(100vw - 64px);
}
:global(.budget-change-preview-dialog .el-dialog__header) {
  margin-right: 0;
  padding: 18px 22px 14px;
  border-bottom: 1px solid #e5eaf0;
}
:global(.budget-change-preview-dialog .el-dialog__body) {
  max-height: calc(100vh - 210px);
  padding: 16px 22px;
  overflow-y: auto;
}
:global(.budget-change-preview-dialog .el-dialog__footer) {
  padding: 12px 22px;
  border-top: 1px solid #e5eaf0;
}
.budget-change-dialog-meta {
  display: flex;
  gap: 24px;
  margin-bottom: 12px;
  color: #7c8997;
  font-size: 12px;
}
.budget-change-dialog-section {
  margin-top: 14px;
}
.budget-change-dialog-section > h3 {
  margin: 0 0 10px;
  padding-left: 10px;
  border-left: 3px solid #86bfff;
  color: #34495e;
  font-size: 14px;
}
.budget-change-section-tip {
  margin: -2px 0 10px 13px;
  color: #8a97a5;
  font-size: 12px;
}
.change-flow-notice {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 12px;
  padding: 10px 12px;
  color: #5d6d7e;
  background: #f5f9ff;
  border: 1px solid #d9e9fb;
  border-radius: 5px;
}
.change-flow-notice svg {
  width: 17px;
  color: #1687f8;
}
.budget-change-product-group {
  margin-top: 10px;
  padding: 0 0 0 28px;
}
.budget-change-product-group h4 {
  margin: 0 0 6px;
  color: #26384b;
  font-size: 14px;
}
.budget-contract-direction {
  margin-top: 10px;
  padding: 12px 14px;
  background: #f7f9fc;
  border: 1px solid #e2e8ef;
  border-radius: 5px;
}
.budget-contract-direction-title {
  display: flex;
  align-items: center;
  gap: 10px;
}
.budget-contract-direction-title strong {
  color: #34495e;
  font-size: 14px;
}
.budget-contract-direction-title > span:not(.el-tag) {
  color: #7f8c99;
  font-size: 12px;
}
.budget-change-product-group :deep(.el-checkbox-group) {
  display: flex;
  flex-wrap: wrap;
  gap: 6px 24px;
}
.budget-change-product-group :deep(.el-checkbox) {
  min-width: 180px;
  margin-right: 0;
}
.budget-change-record-heading {
  margin: 14px 0 8px;
  padding: 8px 10px;
  color: #34495e;
  font-size: 13px;
  background: #eef6ff;
  border-left: 3px solid #86bfff;
}
.budget-product-change-card {
  margin-top: 10px;
  border: 1px solid #e4e9ef;
  border-radius: 4px;
  overflow: hidden;
}
.budget-product-change-title {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 10px;
  color: #5d6d7e;
  font-size: 12px;
  background: #fff8e8;
}
.budget-product-change-card :deep(.el-table) {
  border-right: 0;
  border-bottom: 0;
}
.budget-change-reason-readonly {
  box-sizing: border-box;
  width: 100%;
  min-height: 56px;
  padding: 10px 12px;
  color: #34495e;
  background: #f7f9fb;
  border: 1px solid #e4e9ef;
  border-radius: 4px;
}
.change-reason-form {
  margin-top: 14px;
}
.contract-change-page > .document-layout {
  display: contents;
}
.contract-change-page > .document-layout > .document-scroll {
  grid-column: 1;
  grid-row: 2;
  box-sizing: border-box;
  height: 100%;
  min-height: 0;
  margin-right: 0;
  padding: 14px 18px 80px;
  overflow: auto;
}
.contract-change-page > .document-layout > .approval-page-main {
  grid-column: 1;
  grid-row: 2;
  box-sizing: border-box;
  height: 100%;
  min-height: 0;
  margin-right: 0;
  padding: 0;
  overflow: hidden;
}
.contract-change-page > .document-layout > .approval-page-main > .document-scroll {
  box-sizing: border-box;
  min-width: 0;
  min-height: 0;
  margin-right: 0;
  padding: 14px 18px 0;
  overflow: auto;
}
.contract-change-page.contract-change-readonly > .document-layout > .document-scroll {
  margin-right: 0;
}
.contract-change-page > .document-layout > .contract-side-directory {
  position: relative;
  top: 0 !important;
  right: auto;
  bottom: auto;
  left: auto;
  grid-column: 2;
  grid-row: 2;
  box-sizing: border-box;
  width: auto;
  min-height: 0;
  padding: 10px 12px;
  overflow: visible;
  background: #eef1f5;
  border-left: 1px solid #dfe6ef;
}
.contract-change-page.workbench-collapsed > .document-layout > .document-scroll {
  margin-right: 0;
}
.contract-change-page.workbench-collapsed {
  grid-template-columns: minmax(0, 1fr) 30px;
}
.contract-change-page.workbench-collapsed > .document-layout > .contract-side-directory {
  width: auto;
  padding: 0;
  background: transparent;
}
.contract-change-page .section-card {
  box-sizing: border-box;
  width: 100%;
  max-width: none;
  margin: 0 0 12px;
  padding: 14px 18px;
}
.contract-change-reason-readonly {
  box-sizing: border-box;
  min-height: 66px;
  margin: 0;
  padding: 12px 14px;
  line-height: 1.7;
  color: #34495e;
  background: #f7f9fb;
  border: 1px solid #e4e9ef;
  border-radius: 4px;
}
.contract-change-header {
  min-height: 132px !important;
}
.contract-change-header > .title-block {
  padding-right: 0;
}
.contract-change-header .contract-detail-header-metrics {
  grid-template-columns: repeat(4, minmax(170px, 240px));
}
.contract-change-page .contract-mode-form-item :deep(.el-form-item__content) {
  display: block;
}
.contract-change-page .contract-mode-cards {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}
.contract-change-page .contract-mode-cards :deep(.el-radio) {
  box-sizing: border-box;
  height: auto;
  min-height: 68px;
  margin: 0;
  padding: 13px 14px;
  border: 1px solid #dfe5ec;
  border-radius: 5px;
  background: #fff;
  align-items: flex-start;
}
.contract-change-page .contract-mode-cards :deep(.el-radio.is-checked) {
  border-color: #1687f8;
  background: #f3f8ff;
  box-shadow: 0 0 0 1px #1687f8 inset;
}
.contract-change-page .contract-mode-cards :deep(.el-radio__label) {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 5px;
  white-space: normal;
}
.contract-change-page .contract-mode-cards strong {
  color: #303944;
  font-size: 14px;
}
.contract-change-page .contract-mode-cards span {
  color: #8793a0;
  font-size: 12px;
  line-height: 18px;
}
.change-summary-grid,
.unchanged-settlement-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 14px 22px;
}
.change-summary-grid > div,
.unchanged-settlement-grid > div {
  min-width: 0;
}
.change-summary-grid span,
.unchanged-settlement-grid span {
  display: block;
  margin-bottom: 7px;
  color: #7d8c9b;
  font-size: 12px;
}
.change-summary-grid strong,
.unchanged-settlement-grid strong {
  color: #28394b;
  font-size: 14px;
}
.change-amount-strip {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  margin-bottom: 16px;
  border: 1px solid #e1e7ed;
  border-radius: 5px;
}
.change-amount-strip > div {
  padding: 13px 16px;
  border-right: 1px solid #e1e7ed;
}
.change-amount-strip > div:last-child {
  border-right: 0;
}
.change-amount-strip span {
  display: block;
  margin-bottom: 6px;
  color: #7d8c9b;
  font-size: 12px;
}
.change-amount-strip strong {
  color: #27394b;
  font-size: 18px;
}
.unchanged-rule-note {
  margin: 12px 0 0;
  color: #7c8997;
  font-size: 12px;
}
.change-file-mode {
  margin-bottom: 12px;
}
.change-subtitle {
  margin: 16px 0 12px;
  padding-left: 10px;
  color: #34495e;
  font-size: 14px;
  border-left: 3px solid #86bfff;
}
.contract-change-contract-group {
  margin-top: 12px;
  padding: 0 14px 12px;
  border: 1px solid #e5ebf2;
  border-radius: 5px;
  background: #fff;
}
.contract-change-group-heading {
  min-height: 38px;
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 -14px 10px;
  padding: 0 14px;
  border-bottom: 1px solid #e8edf3;
  border-left: 3px solid #86bfff;
  border-radius: 4px 4px 0 0;
  background: #f7faff;
}
.contract-change-group-heading strong {
  color: #34495e;
  font-size: 15px;
}
.original-contract-detail-collapse {
  margin-top: 18px;
  border: 1px solid #e5ebf2;
  border-radius: 4px;
}
.original-contract-key-fields {
  margin: 8px 0 14px;
}
.contract-change-sku-name {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}
.contract-change-sku-name > span {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.contract-change-value-changed {
  display: inline-block;
  min-width: 52px;
  padding: 3px 7px;
  color: #7a5200;
  font-weight: 600;
  background: #fff5d9;
  border-radius: 3px;
}
.contract-change-readonly-grid {
  margin: 8px 0 14px;
}
.contract-change-page .contract-change-generation-grid {
  grid-template-columns: repeat(4, minmax(0, 1fr));
}
.contract-change-page .contract-change-settlement-grid {
  grid-template-columns: repeat(12, minmax(0, 1fr));
}
.contract-change-page .contract-change-settlement-grid > div {
  grid-column: span 3;
}
.contract-change-page .contract-change-settlement-grid > .contract-change-settlement-compact,
.contract-change-page .contract-change-settlement-grid > .contract-change-settlement-rule {
  grid-column: span 3;
}
.contract-change-readonly-grid strong {
  line-height: 22px;
  font-weight: 500;
}
.contract-change-readonly-wide {
  grid-column: 1 / -1;
}
.original-contract-detail-collapse :deep(.el-collapse-item__header) {
  min-height: 44px;
  padding: 0 14px;
  color: #34495e;
  font-weight: 600;
  background: #f7f9fc;
}
.original-contract-detail-collapse :deep(.el-collapse-item__content) {
  padding: 0 14px 16px;
}
.original-contract-collapse-summary {
  min-width: 0;
  flex: 1;
  display: flex;
  align-items: center;
  gap: 16px;
  padding-right: 10px;
}
.original-contract-collapse-summary strong {
  flex: none;
  color: #34495e;
  font-size: 14px;
}
.original-contract-collapse-summary span {
  min-width: 0;
  overflow: hidden;
  color: #7d8c9b;
  font-size: 12px;
  font-weight: 400;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.original-contract-collapse-summary em {
  flex: none;
  margin-left: auto;
  color: #409eff;
  font-size: 12px;
  font-style: normal;
  font-weight: 500;
}
.original-contract-field-grid {
  padding: 2px 0 14px;
}
.budget-record-collapse {
  border: 1px solid #e5ebf2;
  border-radius: 4px;
}
.budget-record-collapse :deep(.el-collapse-item__header) {
  min-height: 48px;
  padding: 0 14px;
}
.budget-record-collapse :deep(.el-collapse-item__content) {
  padding: 0 14px 14px;
}
.budget-record-title {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  min-width: 0;
}
.budget-record-title > span:not(.el-tag) {
  color: #7d8c9b;
  font-size: 12px;
}
.budget-record-title .budget-record-summary {
  margin-left: auto;
  padding-right: 8px;
  color: #59738f;
}
.budget-history-link {
  margin-top: 12px;
}
.budget-record-content > div:first-child {
  display: grid;
  grid-template-columns: 76px 1fr;
  gap: 12px;
  margin-bottom: 12px;
}
.budget-record-content > div:first-child span {
  color: #7d8c9b;
}
.budget-record-content h4 {
  margin: 16px 0 10px;
  padding: 8px 12px;
  background: #edf6ff;
  color: #34495e;
  font-size: 14px;
}
.budget-record-goods-table :deep(.el-table__body tr:nth-child(odd):not(:first-child) td) {
  border-top: 7px solid #f3f6f9;
}
.budget-record-goods-table :deep(.el-table__body tr:nth-child(even) td) {
  background: #fbfcfe;
}
.budget-record-reason {
  display: grid;
  grid-template-columns: 76px 1fr;
  gap: 12px;
  margin-top: 14px;
}
.budget-record-reason span {
  color: #7d8c9b;
}
.budget-record-content > .el-link {
  margin-top: 12px;
}
.supplement-section-title {
  margin-top: 22px;
  padding-top: 18px;
  border-top: 1px solid #e5ebf2;
}
.change-file-row {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 38px;
}
.change-file-row svg {
  width: 16px;
  color: #8a97a4;
}
.contract-change-impact-tabs :deep(.el-tabs__header) {
  margin: 0 0 12px;
}
.contract-change-impact-tabs :deep(.el-tabs__nav-wrap::after) {
  height: 1px;
  background: #e7edf3;
}
.contract-change-impact-tabs :deep(.el-tabs__item) {
  height: 38px;
  padding: 0 22px;
  color: #607285;
  font-weight: 500;
}
.contract-change-impact-tabs :deep(.el-tabs__item.is-active) {
  color: #1687f8;
}
.contract-change-page .contract-file-table-toolbar {
  display: flex;
  align-items: center;
  gap: 14px;
  min-height: 38px;
  margin-bottom: 10px;
}
.contract-change-page .contract-file-table-toolbar span {
  color: #8996a4;
  font-size: 12px;
}

/* 合同变更沿用现有变更记录的阅读顺序：合同字段、商品、文件。 */
.contract-change-page #contract-change-content {
  display: flex;
  flex-direction: column;
}
.contract-change-page #contract-change-content > .section-heading { order: 0; }
.contract-change-page .contract-change-field-group { order: 1; }
.contract-change-page .contract-change-product-group { order: 2; }
.contract-change-page .contract-change-file-group { order: 3; }
.contract-change-section-title {
  box-sizing: border-box;
  min-height: 30px;
  margin: 16px 0 10px;
  padding: 4px 0 4px 10px;
  border: 0;
  border-left: 3px solid #9fc9f3;
  border-radius: 0;
  background: transparent;
  color: #44515f;
  font-size: 13px;
  font-weight: 600;
  line-height: 22px;
}

/* 三级分组标题：弱于二级标题，不再重复使用蓝色竖线。 */
.contract-change-page .change-subtitle,
.contract-change-page .budget-record-content h4,
.contract-change-page .contract-change-contract-group .contract-field-group-title {
  min-height: auto;
  margin: 16px 0 10px;
  padding: 0 0 8px;
  border: 0;
  border-bottom: 1px solid #edf1f5;
  background: transparent;
  color: #526579;
  font-size: 13px;
  font-weight: 600;
  line-height: 20px;
}

/* 全部业务页折叠入口统一为“预算修改记录”的整行折叠样式。 */
.document-page .secondary-contract-info,
.document-page .budget-detail-accordion,
.document-page .budget-record-collapse,
.document-page .original-contract-detail-collapse {
  overflow: hidden;
  margin-top: 14px;
  border: 1px solid #e5ebf2;
  border-radius: 4px;
  background: #fff;
}
.document-page .secondary-contract-info :deep(.el-collapse-item),
.document-page .budget-detail-accordion :deep(.el-collapse-item),
.document-page .budget-record-collapse :deep(.el-collapse-item),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item) {
  margin: 0;
  overflow: hidden;
  border: 0;
  border-radius: 0;
  background: #fff;
  box-shadow: none;
}
.document-page .secondary-contract-info :deep(.el-collapse-item + .el-collapse-item),
.document-page .budget-detail-accordion :deep(.el-collapse-item + .el-collapse-item),
.document-page .budget-record-collapse :deep(.el-collapse-item + .el-collapse-item),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item + .el-collapse-item) {
  border-top: 1px solid #e5ebf2;
}
.document-page .secondary-contract-info :deep(.el-collapse-item__header),
.document-page .budget-detail-accordion :deep(.el-collapse-item__header),
.document-page .budget-record-collapse :deep(.el-collapse-item__header),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item__header),
.document-page .secondary-contract-info :deep(.el-collapse-item.is-active .el-collapse-item__header),
.document-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header),
.document-page .budget-record-collapse :deep(.el-collapse-item.is-active .el-collapse-item__header),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  min-height: 48px;
  height: auto;
  padding: 0 14px;
  border: 0;
  border-radius: 0;
  background: #fff;
  color: #34495e;
  font-size: 14px;
  font-weight: 600;
  line-height: 22px;
}
.document-page .secondary-contract-info :deep(.el-collapse-item.is-active .el-collapse-item__header),
.document-page .budget-detail-accordion :deep(.el-collapse-item.is-active .el-collapse-item__header),
.document-page .budget-record-collapse :deep(.el-collapse-item.is-active .el-collapse-item__header),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  border-bottom: 1px solid #e8edf3;
  background: #f8fafc;
}
.document-page .secondary-contract-info :deep(.el-collapse-item__header::before),
.document-page .budget-detail-accordion :deep(.el-collapse-item__header::before),
.document-page .budget-record-collapse :deep(.el-collapse-item__header::before),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item__header::before) {
  display: none;
}
.document-page .secondary-contract-info :deep(.el-collapse-item__arrow),
.document-page .budget-detail-accordion :deep(.el-collapse-item__arrow),
.document-page .budget-record-collapse :deep(.el-collapse-item__arrow),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item__arrow) {
  margin-left: 12px;
  color: #6f8193;
  font-size: 14px;
}
.document-page .secondary-contract-info :deep(.el-collapse-item__wrap),
.document-page .budget-detail-accordion :deep(.el-collapse-item__wrap),
.document-page .budget-record-collapse :deep(.el-collapse-item__wrap),
.document-page .original-contract-detail-collapse :deep(.el-collapse-item__wrap) {
  border: 0;
}
.document-page .budget-detail-accordion .budget-disclosure-title > span {
  color: #34495e;
  font-weight: 600;
}

/* 合同信息中的低频字段采用轻量折叠行，不再形成独立灰色卡片。 */
.document-page .contract-info-disclosure {
  margin-top: 10px;
  border: 0;
  border-top: 1px solid #e8edf3;
  border-bottom: 1px solid #e8edf3;
  border-radius: 0;
  background: #fff;
}
.document-page .contract-info-disclosure :deep(.el-collapse-item__header),
.document-page .contract-info-disclosure :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  min-height: 46px;
  padding: 0 2px;
  border: 0;
  background: #fff;
}
.document-page .contract-info-disclosure :deep(.el-collapse-item.is-active .el-collapse-item__header) {
  border-bottom: 1px solid #edf1f5;
}
.document-page .contract-info-disclosure :deep(.el-collapse-item__content) {
  padding: 6px 0 4px;
}
.contract-info-collapse-summary {
  min-width: 0;
  flex: 1;
  display: flex;
  align-items: center;
  gap: 14px;
  padding-right: 8px;
}
.contract-info-collapse-summary strong {
  flex: none;
  color: #34495e;
  font-size: 14px;
  font-weight: 600;
}
.contract-info-collapse-summary span {
  min-width: 0;
  overflow: hidden;
  color: #8795a4;
  font-size: 12px;
  font-weight: 400;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.document-page .contract-info-disclosure :deep(.el-collapse-item.is-active .contract-info-collapse-summary span) {
  display: none;
}
.document-page .contract-disclosure-subtitle,
.contract-change-page .contract-change-contract-group .contract-change-secondary-title {
  box-sizing: border-box;
  min-height: 26px;
  margin: 14px 0 10px;
  padding: 2px 0 2px 10px;
  border: 0;
  border-left: 3px solid #9fc9f3 !important;
  border-radius: 0;
  background: transparent;
  color: #44515f;
  font-size: 14px;
  font-weight: 600;
  line-height: 22px;
}
/* 合同变更完整信息内部统一为三级横线分组，避免与外层二级标题混用。 */
.contract-change-page .contract-change-contract-group .contract-change-tertiary-title,
.contract-change-page .contract-change-contract-group .contract-disclosure-subtitle {
  box-sizing: border-box;
  width: 100%;
  min-height: auto;
  margin: 14px 0 10px;
  padding: 0 0 8px;
  border: 0 !important;
  border-bottom: 1px solid #edf1f5 !important;
  background: transparent;
  color: #526579;
  font-size: 13px;
  font-weight: 600;
  line-height: 20px;
}
.contract-change-page .contract-file-section-heading {
  display: block;
  margin-bottom: 0;
}
.contract-detail-page .contract-info-disclosure .contract-disclosure-subtitle-cell {
  padding-left: 16px !important;
}
.contract-detail-page .contract-info-disclosure .contract-disclosure-subtitle-cell .contract-disclosure-subtitle {
  width: 100%;
}
.contract-change-supplement-disclosure {
  margin-bottom: 2px;
}
@media (max-width: 1180px) {
  .contract-detail-page .contract-detail-info .contract-detail-info-grid > .el-col {
    grid-column: span 6;
  }
  .contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-field-group-title,
  .contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-detail-delivery-grid {
    grid-column: 1 / -1;
  }
  .contract-change-page .contract-change-settlement-grid > div {
    grid-column: span 6;
  }
  .contract-change-page .contract-change-settlement-grid > .contract-change-settlement-rule {
    grid-column: 1 / -1;
  }
}
@media (max-width: 760px) {
  .contract-detail-page .contract-detail-info .contract-detail-info-grid > .el-col,
  .contract-change-page .contract-change-settlement-grid > div {
    grid-column: 1 / -1;
  }
  .contract-change-page .contract-change-generation-grid {
    grid-template-columns: 1fr;
  }
}

/* 基础字段值统一使用正常字重；仅标题摘要、计算结果、合计和异常值突出。 */
.budget-readonly-page #basic .detail-result strong,
.budget-readonly-page article :deep(.el-input.is-disabled .el-input__inner),
.budget-readonly-page article :deep(.el-select__selected-item),
.budget-readonly-page article :deep(.el-input-number .el-input__inner),
.budget-readonly-page article :deep(.el-date-editor .el-input__inner),
.contract-detail-page article :deep(.el-input.is-disabled .el-input__inner),
.contract-detail-page article :deep(.el-select__selected-item),
.contract-detail-page article :deep(.el-input-number .el-input__inner),
.contract-detail-page article :deep(.el-date-editor .el-input__inner),
.contract-detail-page .contract-readonly-value,
.contract-edit-page .contract-readonly-value,
.order-detail-page .contract-readonly-value,
.order-audit-page .contract-readonly-value,
.order-detail-page .order-readonly-value,
.order-audit-page .order-readonly-value,
.order-edit-page .order-readonly-value,
.contract-change-page .change-summary-grid strong,
.contract-change-page .unchanged-settlement-grid strong,
.contract-change-page .budget-record-reason strong,
.embedded-budget-basic-grid strong {
  font-weight: 400 !important;
}
.order-detail-page .contract-readonly-value,
.order-audit-page .contract-readonly-value {
  min-height: 28px;
  color: #24364b;
  font-size: 14px;
  line-height: 1.7;
  overflow-wrap: anywhere;
}
.budget-readonly-page .detail-money strong,
.budget-readonly-page #plan .metric-grid strong,
.contract-detail-page .detail-money strong,
.order-result-value,
.goods-table-summary strong {
  font-weight: 600 !important;
}

/* 低流速商品在所有商品表格中统一使用名称前置的橙色标签。 */
.goods-name-with-warning {
  max-width: 100%;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
}
.goods-name-with-warning > span:last-child {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.low-flow-product-tag {
  flex: none;
  margin: 0;
  border-color: #f3c77b;
  background: #fff8e8;
  color: #a96800;
  font-weight: 500;
}
.budget-change-product-group h4,
.budget-product-change-title > span {
  display: flex;
  align-items: center;
  gap: 6px;
}

/* 提醒统一使用橙色标签；风险状态使用红色标签，金额使用红色文字。 */
.flow-status-reminders .reminder-status-tag {
  padding: 1px 6px;
  border: 1px solid #f3d19e;
  border-radius: 8px;
  background: #fff8e8;
  color: #ad6800;
  font-size: 10px;
  font-weight: 600;
  line-height: 16px;
  white-space: nowrap;
}
@media (max-width: 1366px) {
  .change-summary-grid,
  .unchanged-settlement-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .contract-change-page {
    grid-template-columns: minmax(0, 1fr) 270px;
  }
  .contract-change-page.workbench-collapsed {
    grid-template-columns: minmax(0, 1fr) 30px;
  }
}

/* 创建、编辑的普通短字段保持四列；长条款可跨两列或整行。 */
.contract-edit-page .contract-info-block > :deep(.el-form > .el-row > .el-col-8),
.contract-edit-page .contract-info-block > :deep(.el-form > .el-row > .el-col-6:not(.contract-long-field)) {
  max-width: 25%;
  flex: 0 0 25%;
}
.contract-edit-page .contract-info-block > :deep(.el-form > .el-row > .contract-long-field) {
  max-width: 100%;
  flex: 0 0 100%;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .el-col {
  grid-column: span 3;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-field-group-title,
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-detail-delivery-grid {
  grid-column: 1 / -1;
}
.contract-detail-page .contract-detail-info .contract-detail-info-grid > .contract-detail-settlement-field {
  grid-column: 1 / -1;
}

/* 二级标题统一使用同一蓝色竖线、文字间距和上下节奏。 */
:is(.budget-subsection-title, .subsection-heading, .contract-field-group-title, .contract-change-section-title, .contract-disclosure-subtitle) {
  box-sizing: border-box;
  min-height: 26px;
  margin: 10px 0 8px;
  padding: 2px 0 2px 9px;
  border: 0;
  border-left: 3px solid #8fc5ff;
  border-radius: 0;
  background: transparent;
  color: #34495e;
  font-size: 14px;
  font-weight: 600;
  line-height: 22px;
}
.section-heading + :is(.budget-subsection-title, .subsection-heading, .contract-field-group-title, .contract-change-section-title),
.section-heading + * > :is(.budget-subsection-title, .subsection-heading, .contract-field-group-title, .contract-change-section-title):first-child {
  margin-top: 8px;
}

/* 关联单据摘要紧跟一级标题，避免标题与第一行内容之间出现大块留白。 */
.contract-detail-page .contract-related-section-card > .section-heading {
  margin-bottom: 8px;
  padding-bottom: 10px;
}
.contract-detail-page .contract-related-section-card > :is(.contract-source-order-panel, .linked-budget-summary) {
  margin-top: 0;
}
.contract-edit-page .contract-related-group > h3 {
  margin-bottom: 4px;
  padding-bottom: 8px;
}
.contract-edit-page .contract-related-group > .budget-reference-block:first-of-type .linked-budget-summary {
  margin-top: 0;
}

/* 业务标签统一为蓝色，状态、风险和提醒标签继续使用各自语义颜色。 */
.business-tag-list :deep(.el-tag),
.business-tag-select :deep(.el-tag) {
  border-color: #b7d9ff;
  background: #ecf5ff;
  color: #1687f8;
}
.budget-business-tags-field,
.budget-valid-days-field { order: 0; }

/* 订单详情和审批只在顶部保留金额与账期两个摘要。 */
.order-header-summary {
  display: flex;
  align-items: center;
  gap: 0;
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid #e8edf3;
}
.order-header-summary > div {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 190px;
  padding: 0 20px;
  border-right: 1px solid #e3e9ef;
}
.order-header-summary > div:first-child { padding-left: 0; }
.order-header-summary > div:last-child { border-right: 0; }
.order-header-summary span { color: #7b8b9d; font-size: 12px; }
.order-header-summary strong { color: #24364b; font-size: 15px; font-weight: 700; }

/* 合同顶部操作允许换行；归档始终作为直接操作，不放入更多菜单。 */
.contract-title-download-action {
  height: auto;
  margin-left: 2px;
  padding: 2px 0;
  font-size: 13px;
  font-weight: 500;
}
.contract-seal-status-value {
  color: #53657a;
  font-weight: 600;
}
.contract-seal-status-value.completed {
  color: #52a832;
}
.contract-detail-actions {
  max-width: 620px;
  flex-wrap: wrap;
  justify-content: flex-end;
}
.contract-copy-link-action {
  padding-inline: 8px;
  color: #53657a;
}
.contract-copy-link-action:hover,
.contract-copy-link-action:focus {
  color: #1890ff;
  background: #f2f8ff;
}
.contract-action-divider {
  width: 1px;
  height: 24px;
  margin: 0 4px;
  background: #d8e0e8;
}
.contract-change-completed-actions {
  align-self: flex-start;
}

@media (max-width: 1180px) {
  .contract-change-page,
  .contract-change-page.workbench-collapsed {
    grid-template-columns: minmax(0, 1fr);
  }
  .contract-change-page > .document-layout > .contract-side-directory {
    display: none;
  }
  .contract-change-header {
    min-height: 0 !important;
  }
  .contract-change-header > .title-block {
    padding-right: 0;
  }
  .contract-change-header > .budget-create-header-actions {
    position: static;
    max-width: none;
    margin-top: 10px;
    justify-content: flex-start;
  }
  .contract-change-header .contract-detail-header-metrics {
    display: flex;
    flex-wrap: wrap;
    gap: 10px 0;
  }
}
@media (max-width: 760px) {
  .contract-change-page {
    left: 0;
  }
  .contract-change-header > .budget-create-header-actions {
    width: 100%;
  }
}

/* 审批操作栏属于正文区域，不越过右侧工作台，并强化当前关键动作。 */
.approval-page-main > .approval-operation-dock.compact {
  border-top: 3px solid #1890ff;
  background: #fafdff;
  box-shadow: 0 -8px 24px rgba(24, 144, 255, 0.14);
}
.approval-compact-label::before {
  display: inline-block;
  width: 6px;
  height: 6px;
  margin-right: 8px;
  border-radius: 50%;
  background: #1890ff;
  content: "";
  vertical-align: 2px;
}
.approval-compact-fields > :deep(.el-button--primary) {
  min-width: 96px;
  font-weight: 600;
}

@media (max-width: 1180px) {
  .contract-edit-page .contract-info-block > :deep(.el-form > .el-row > .el-col-8),
  .contract-edit-page .contract-info-block > :deep(.el-form > .el-row > .el-col-6:not(.contract-long-field)) {
    max-width: 50%;
    flex-basis: 50%;
  }
  .order-header-summary { flex-wrap: wrap; row-gap: 10px; }
}
@media (max-width: 760px) {
  .contract-edit-page .contract-info-block > :deep(.el-form > .el-row > .el-col-8),
  .contract-edit-page .contract-info-block > :deep(.el-form > .el-row > .el-col-6:not(.contract-long-field)) {
    max-width: 100%;
    flex-basis: 100%;
  }
}

/* 订单详情与审批采用紧凑只读密度；新建、编辑继续保留原输入空间。 */
.order-detail-page .section-heading,
.order-audit-page .section-heading {
  margin-bottom: 10px;
  padding-bottom: 8px;
}
.order-detail-page .subsection-heading,
.order-audit-page .subsection-heading {
  min-height: 26px;
  margin: 14px 0 8px;
  padding: 2px 0 2px 10px;
  line-height: 22px;
}
.order-detail-page .section-heading + .subsection-heading,
.order-audit-page .section-heading + .subsection-heading,
.order-detail-page .section-heading + .el-form .subsection-heading:first-child,
.order-audit-page .section-heading + .el-form .subsection-heading:first-child {
  margin-top: 8px;
}
.order-detail-page article :deep(.el-form-item),
.order-audit-page article :deep(.el-form-item),
.order-detail-page .order-settlement-grid :deep(.el-form-item),
.order-audit-page .order-settlement-grid :deep(.el-form-item) {
  display: block;
  min-height: 0;
  margin-bottom: 6px;
  grid-template-rows: none;
}
.order-detail-page .order-field-grid :deep(.el-form-item__label),
.order-audit-page .order-field-grid :deep(.el-form-item__label),
.order-detail-page .order-settlement-grid :deep(.el-form-item__label),
.order-audit-page .order-settlement-grid :deep(.el-form-item__label) {
  display: block;
  min-height: 18px;
  margin: 0 0 4px;
  padding: 0;
  line-height: 18px;
}
.order-detail-page .order-field-grid :deep(.el-form-item__content),
.order-audit-page .order-field-grid :deep(.el-form-item__content),
.order-detail-page .order-settlement-grid :deep(.el-form-item__content),
.order-audit-page .order-settlement-grid :deep(.el-form-item__content) {
  min-height: 23px;
  line-height: 23px;
}
.order-detail-page .order-derived-field-grid,
.order-audit-page .order-derived-field-grid,
.order-detail-page .order-support-field-grid,
.order-audit-page .order-support-field-grid {
  margin-top: 0;
}

</style>
