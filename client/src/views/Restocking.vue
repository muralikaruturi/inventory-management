<template>
  <div class="restocking-view">

    <!-- Page header -->
    <div class="view-header">
      <h2>Restocking Recommendations</h2>
      <p class="subtitle">Set your available budget to see which items to restock within budget.</p>
    </div>

    <!-- Budget slider card -->
    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">Available Budget</h3>
      </div>
      <div class="budget-body">
        <div class="budget-display">{{ formatCurrency(budget) }}</div>
        <input type="range" min="50000" max="1000000" step="10000" v-model.number="budget" class="budget-slider" />
        <div class="budget-range-labels">
          <span>$50K</span>
          <span>$1M</span>
        </div>
      </div>
    </div>

    <!-- Loading state -->
    <div v-if="loading" class="loading-state">Loading recommendations...</div>

    <!-- Error state -->
    <div v-else-if="error" class="error-state">{{ error }}</div>

    <!-- Content -->
    <div v-else>

      <!-- Success banner -->
      <div v-if="orderSuccess" class="success-banner">
        Order submitted successfully! Check the Orders tab to see your restocking order.
      </div>

      <!-- Error banner -->
      <div v-if="orderError" class="error-banner">{{ orderError }}</div>

      <!-- Summary bar -->
      <div class="summary-bar">
        <div class="summary-item">
          <span class="summary-label">Items Selected</span>
          <span class="summary-value">{{ selectedItems.length }} of {{ recommendations.length }}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Total Cost</span>
          <span class="summary-value">{{ formatCurrency(totalCost) }}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Remaining Budget</span>
          <span class="summary-value" :class="{ 'negative': remainingBudget < 0 }">{{ formatCurrency(remainingBudget) }}</span>
        </div>
      </div>

      <!-- Recommendations card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            Recommended Items
            <span class="item-count">{{ recommendations.length }} items fit within budget</span>
          </h3>
          <div class="header-actions">
            <button class="btn-link" @click="selectAll">Select All</button>
            <button class="btn-link" @click="deselectAll">Deselect All</button>
          </div>
        </div>

        <!-- Empty state -->
        <div v-if="recommendations.length === 0" class="empty-state">
          No items need restocking within this budget. Try increasing the budget.
        </div>

        <!-- Table -->
        <div v-else class="table-container">
          <table class="recommendations-table">
            <thead>
              <tr>
                <th class="col-check"></th>
                <th>Item</th>
                <th>Category</th>
                <th>Warehouse</th>
                <th class="col-num">On Hand</th>
                <th class="col-num">Reorder Pt</th>
                <th class="col-num">Qty to Order</th>
                <th class="col-num">Unit Cost</th>
                <th class="col-num">Item Total</th>
                <th>Trend</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku"
                  :class="{ 'row-deselected': !selectedSkus.has(item.sku) }">
                <td class="col-check">
                  <input type="checkbox"
                         :checked="selectedSkus.has(item.sku)"
                         @change="toggleItem(item.sku)" />
                </td>
                <td>
                  <strong>{{ item.name }}</strong>
                  <div class="sku-label">{{ item.sku }}</div>
                </td>
                <td>{{ item.category }}</td>
                <td>{{ item.warehouse }}</td>
                <td class="col-num">{{ item.quantity_on_hand.toLocaleString() }}</td>
                <td class="col-num">{{ item.reorder_point.toLocaleString() }}</td>
                <td class="col-num"><strong>{{ item.quantity_to_order.toLocaleString() }}</strong></td>
                <td class="col-num">${{ item.unit_cost.toLocaleString() }}</td>
                <td class="col-num"><strong>{{ formatCurrency(item.item_total) }}</strong></td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Place Order -->
        <div class="order-footer">
          <button class="btn-primary"
                  :disabled="selectedItems.length === 0 || orderLoading || orderSuccess"
                  @click="placeOrder">
            {{ orderLoading ? 'Placing Order...' : 'Place Order' }}
          </button>
          <span v-if="selectedItems.length > 0" class="order-summary-text">
            {{ selectedItems.length }} items · {{ formatCurrency(totalCost) }}
          </span>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(false)
    const error = ref(null)
    const budget = ref(200000)
    const recommendations = ref([])
    const selectedSkus = ref(new Set())
    const orderLoading = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(null)

    const selectedItems = computed(() =>
      recommendations.value.filter(r => selectedSkus.value.has(r.sku))
    )

    const totalCost = computed(() =>
      selectedItems.value.reduce((sum, item) => sum + item.item_total, 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const loadRecommendations = async (budgetVal) => {
      try {
        loading.value = true
        error.value = null
        const data = await api.getRestockingRecommendations(budgetVal)
        recommendations.value = data
        selectedSkus.value = new Set(data.map(r => r.sku))
      } catch (err) {
        error.value = 'Failed to load recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    let debounceTimer = null
    watch(budget, (val) => {
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => loadRecommendations(val), 400)
    })

    const toggleItem = (sku) => {
      const s = new Set(selectedSkus.value)
      if (s.has(sku)) s.delete(sku)
      else s.add(sku)
      selectedSkus.value = s
    }

    const selectAll = () => {
      selectedSkus.value = new Set(recommendations.value.map(r => r.sku))
    }

    const deselectAll = () => {
      selectedSkus.value = new Set()
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0) return
      try {
        orderLoading.value = true
        orderError.value = null
        await api.submitRestockingOrder({
          items: selectedItems.value.map(i => ({
            sku: i.sku,
            name: i.name,
            quantity: i.quantity_to_order,
            unit_cost: i.unit_cost
          })),
          total_value: Math.round(totalCost.value * 100) / 100
        })
        orderSuccess.value = true
      } catch (err) {
        orderError.value = 'Failed to submit order. Please try again.'
        console.error(err)
      } finally {
        orderLoading.value = false
      }
    }

    const formatCurrency = (val) =>
      val.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })

    onMounted(() => loadRecommendations(budget.value))

    return {
      loading,
      error,
      budget,
      recommendations,
      selectedSkus,
      orderLoading,
      orderSuccess,
      orderError,
      selectedItems,
      totalCost,
      remainingBudget,
      toggleItem,
      selectAll,
      deselectAll,
      placeOrder,
      formatCurrency
    }
  }
}
</script>

<style scoped>
.restocking-view {
  padding: 24px;
  max-width: 1400px;
  margin: 0 auto;
}

.view-header {
  margin-bottom: 24px;
}

.view-header h2 {
  font-size: 22px;
  font-weight: 700;
  color: #0f172a;
}

.view-header .subtitle {
  color: #64748b;
  margin-top: 4px;
  font-size: 14px;
}

.budget-card .budget-body {
  padding: 24px;
}

.budget-display {
  font-size: 36px;
  font-weight: 800;
  color: #0f172a;
  margin-bottom: 16px;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: #3b82f6;
  cursor: pointer;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  color: #94a3b8;
  font-size: 12px;
  margin-top: 6px;
}

.summary-bar {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-bottom: 24px;
}

.summary-item {
  background: #fff;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 16px 20px;
}

.summary-label {
  display: block;
  font-size: 12px;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  font-weight: 600;
  margin-bottom: 6px;
}

.summary-value {
  font-size: 20px;
  font-weight: 700;
  color: #0f172a;
}

.summary-value.negative {
  color: #ef4444;
}

.recommendations-table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;
}

.recommendations-table th {
  text-align: left;
  padding: 10px 12px;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #64748b;
  background: #f8fafc;
  border-bottom: 2px solid #e2e8f0;
}

.recommendations-table td {
  padding: 12px;
  font-size: 13px;
  border-bottom: 1px solid #f1f5f9;
  vertical-align: middle;
}

.col-check {
  width: 40px;
}

.col-num {
  text-align: right;
  width: 100px;
}

.sku-label {
  font-size: 11px;
  color: #94a3b8;
  font-family: monospace;
  margin-top: 2px;
}

.row-deselected {
  opacity: 0.4;
}

.header-actions {
  display: flex;
  gap: 12px;
}

.btn-link {
  background: none;
  border: none;
  color: #3b82f6;
  cursor: pointer;
  font-size: 13px;
  padding: 0;
}

.btn-link:hover {
  text-decoration: underline;
}

.item-count {
  font-size: 13px;
  font-weight: 400;
  color: #64748b;
  margin-left: 8px;
}

.order-footer {
  padding: 16px 20px;
  border-top: 1px solid #e2e8f0;
  display: flex;
  align-items: center;
  gap: 16px;
}

.btn-primary {
  background: #0f172a;
  color: #fff;
  border: none;
  padding: 10px 24px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.btn-primary:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.btn-primary:not(:disabled):hover {
  background: #1e293b;
}

.order-summary-text {
  color: #64748b;
  font-size: 13px;
}

.success-banner {
  background: #f0fdf4;
  border: 1px solid #86efac;
  border-radius: 8px;
  padding: 14px 18px;
  margin-bottom: 20px;
  color: #15803d;
  font-weight: 600;
}

.error-banner {
  background: #fef2f2;
  border: 1px solid #fca5a5;
  border-radius: 8px;
  padding: 14px 18px;
  margin-bottom: 20px;
  color: #dc2626;
}

.loading-state,
.empty-state {
  padding: 40px;
  text-align: center;
  color: #94a3b8;
}

.error-state {
  padding: 20px;
  text-align: center;
  color: #ef4444;
}
</style>
