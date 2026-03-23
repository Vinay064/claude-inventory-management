<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Budget-aware restocking recommendations based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading restocking data...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Success Banner -->
      <div v-if="successOrder" class="success-banner">
        <div class="success-banner-content">
          <span class="success-text">
            Restocking order <strong>{{ successOrder.id }}</strong> submitted — view it in the
            <router-link to="/orders" class="orders-link">Orders tab</router-link>
          </span>
          <button class="btn-reset" @click="resetAfterOrder">Place Another Order</button>
        </div>
      </div>

      <!-- Controls Row -->
      <div class="card controls-card">
        <div class="controls-row">
          <!-- Budget Slider -->
          <div class="budget-control">
            <label class="control-label">Budget</label>
            <div class="slider-value">{{ formatCurrency(budget) }}</div>
            <input
              type="range"
              class="budget-slider"
              :min="0"
              :max="50000"
              :step="500"
              v-model.number="budget"
            />
            <div class="slider-range-labels">
              <span>$0</span>
              <span>$50,000</span>
            </div>
          </div>

          <!-- Warehouse Selector -->
          <div class="warehouse-control">
            <label class="control-label">Warehouse</label>
            <select class="warehouse-select" v-model="selectedWarehouse">
              <option value="San Francisco">San Francisco</option>
              <option value="London">London</option>
              <option value="Tokyo">Tokyo</option>
            </select>
          </div>
        </div>
      </div>

      <!-- Stats Row -->
      <div class="stats-grid stats-3col">
        <div class="stat-card">
          <div class="stat-label">Items Recommended</div>
          <div class="stat-value">{{ recommendedItems.length }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Total Cost</div>
          <div class="stat-value">{{ formatCurrency(totalRecommendedCost) }}</div>
        </div>
        <div :class="['stat-card', budgetRemaining >= 0 ? 'success' : 'danger']">
          <div class="stat-label">Budget Remaining</div>
          <div class="stat-value">{{ formatCurrency(budgetRemaining) }}</div>
        </div>
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Restocking Recommendations</h3>
          <div class="card-header-actions">
            <button
              class="btn-place-order"
              :disabled="recommendedItems.length === 0 || orderSubmitting"
              @click="placeOrder"
            >
              <span v-if="orderSubmitting">Submitting...</span>
              <span v-else>
                Place Order — {{ formatCurrency(totalRecommendedCost) }}
              </span>
            </button>
          </div>
        </div>

        <div v-if="enrichedItems.length === 0" class="empty-state">
          No items with growing demand found.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Category</th>
                <th>Current Demand</th>
                <th>Forecasted</th>
                <th>Qty to Order</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
                <th>Lead Time</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in enrichedItems"
                :key="item.item_sku"
                :class="isRecommended(item) ? 'row-recommended' : 'row-over-budget'"
              >
                <td>
                  <span :class="{ 'text-muted': !isRecommended(item) }">
                    {{ item.item_name }}
                  </span>
                </td>
                <td>
                  <strong :class="{ 'text-muted': !isRecommended(item) }">
                    {{ item.item_sku }}
                  </strong>
                </td>
                <td>
                  <span :class="{ 'text-muted': !isRecommended(item) }">
                    {{ item.category }}
                  </span>
                </td>
                <td :class="{ 'text-muted': !isRecommended(item) }">
                  {{ item.current_demand }}
                </td>
                <td>
                  <strong :class="{ 'text-muted': !isRecommended(item) }">
                    {{ item.forecasted_demand }}
                  </strong>
                </td>
                <td :class="{ 'text-muted': !isRecommended(item) }">
                  {{ item.restock_qty }}
                </td>
                <td :class="{ 'text-muted': !isRecommended(item) }">
                  {{ formatCurrency(item.unit_cost) }}
                </td>
                <td>
                  <strong :class="{ 'text-muted': !isRecommended(item) }">
                    {{ formatCurrency(item.item_cost) }}
                  </strong>
                </td>
                <td :class="{ 'text-muted': !isRecommended(item) }">
                  {{ item.lead_time }}
                </td>
                <td>
                  <span
                    :class="['badge', isRecommended(item) ? 'success' : 'danger']"
                  >
                    {{ isRecommended(item) ? 'Within Budget' : 'Over Budget' }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

const LEAD_TIMES = {
  'circuit boards': '14d',
  'sensors': '10d',
  'actuators': '12d',
  'controllers': '14d',
  'power supplies': '8d'
}

function getLeadTime(category) {
  if (!category) return '10d'
  return LEAD_TIMES[category.toLowerCase()] || '10d'
}

function formatCurrency(value) {
  if (typeof value !== 'number' || isNaN(value)) return '$0'
  return value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })
}

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const orderSubmitting = ref(false)
    const successOrder = ref(null)

    const budget = ref(10000)
    const selectedWarehouse = ref('San Francisco')

    const demandForecasts = ref([])
    const inventoryItems = ref([])

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        demandForecasts.value = forecasts
        inventoryItems.value = inventory
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    // Build inventory lookup by SKU
    const inventoryBySku = computed(() => {
      const map = {}
      for (const item of inventoryItems.value) {
        if (item.sku) map[item.sku] = item
      }
      return map
    })

    // Enrich demand forecasts with inventory data, filter and sort
    const enrichedItems = computed(() => {
      const result = []

      for (const forecast of demandForecasts.value) {
        const inv = inventoryBySku.value[forecast.item_sku]
        if (!inv) continue

        const demand_delta = forecast.forecasted_demand - forecast.current_demand
        if (demand_delta <= 0) continue

        const restock_qty = Math.max(
          forecast.forecasted_demand - inv.quantity_on_hand,
          Math.ceil(forecast.forecasted_demand * 0.5)
        )
        const item_cost = restock_qty * inv.unit_cost

        result.push({
          item_sku: forecast.item_sku,
          item_name: forecast.item_name,
          category: inv.category,
          current_demand: forecast.current_demand,
          forecasted_demand: forecast.forecasted_demand,
          demand_delta,
          restock_qty,
          unit_cost: inv.unit_cost,
          item_cost,
          quantity_on_hand: inv.quantity_on_hand,
          lead_time: getLeadTime(inv.category)
        })
      }

      // Sort descending by demand_delta
      result.sort((a, b) => b.demand_delta - a.demand_delta)
      return result
    })

    // Greedy selection within budget
    const recommendedItems = computed(() => {
      const selected = []
      let running = 0
      for (const item of enrichedItems.value) {
        if (running + item.item_cost <= budget.value) {
          selected.push(item)
          running += item.item_cost
        }
      }
      return selected
    })

    const recommendedSkus = computed(() => {
      return new Set(recommendedItems.value.map(i => i.item_sku))
    })

    const totalRecommendedCost = computed(() => {
      return recommendedItems.value.reduce((sum, i) => sum + i.item_cost, 0)
    })

    const budgetRemaining = computed(() => {
      return budget.value - totalRecommendedCost.value
    })

    const isRecommended = (item) => {
      return recommendedSkus.value.has(item.item_sku)
    }

    const placeOrder = async () => {
      if (recommendedItems.value.length === 0) return
      orderSubmitting.value = true
      error.value = null
      try {
        const orderPayload = {
          items: recommendedItems.value.map(i => ({
            item_sku: i.item_sku,
            item_name: i.item_name,
            category: i.category,
            quantity: i.restock_qty,
            unit_cost: i.unit_cost
          })),
          total_cost: totalRecommendedCost.value,
          warehouse: selectedWarehouse.value,
          notes: 'Auto-generated by Restocking Planner'
        }
        const result = await api.createRestockingOrder(orderPayload)
        successOrder.value = result
      } catch (err) {
        error.value = 'Failed to submit restocking order: ' + err.message
        console.error(err)
      } finally {
        orderSubmitting.value = false
      }
    }

    const resetAfterOrder = () => {
      successOrder.value = null
      budget.value = 10000
      selectedWarehouse.value = 'San Francisco'
    }

    onMounted(loadData)

    return {
      loading,
      error,
      orderSubmitting,
      successOrder,
      budget,
      selectedWarehouse,
      enrichedItems,
      recommendedItems,
      totalRecommendedCost,
      budgetRemaining,
      isRecommended,
      placeOrder,
      resetAfterOrder,
      formatCurrency
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

/* Success Banner */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 8px;
  padding: 1rem 1.25rem;
  margin-bottom: 1.25rem;
}

.success-banner-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

.success-text {
  font-size: 0.938rem;
  color: #065f46;
}

.orders-link {
  color: #065f46;
  font-weight: 700;
  text-decoration: underline;
}

.orders-link:hover {
  color: #047857;
}

.btn-reset {
  background: white;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.btn-reset:hover {
  background: #ecfdf5;
}

/* Controls Card */
.controls-card {
  margin-bottom: 1.25rem;
}

.controls-row {
  display: flex;
  align-items: flex-start;
  gap: 3rem;
  flex-wrap: wrap;
}

.control-label {
  display: block;
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.5rem;
}

/* Budget Slider */
.budget-control {
  flex: 1;
  min-width: 280px;
  max-width: 480px;
}

.slider-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin-bottom: 0.75rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  transition: background 0.2s;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.2s;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 1px 8px rgba(37, 99, 235, 0.6);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-slider::-webkit-slider-runnable-track {
  height: 6px;
  border-radius: 3px;
}

.budget-slider::-moz-range-track {
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
}

.slider-range-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.375rem;
  font-size: 0.75rem;
  color: #94a3b8;
}

/* Warehouse Selector */
.warehouse-control {
  min-width: 200px;
}

.warehouse-select {
  width: 100%;
  padding: 0.625rem 0.875rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.938rem;
  color: #0f172a;
  background: white;
  cursor: pointer;
  outline: none;
  transition: border-color 0.2s;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' viewBox='0 0 24 24' fill='none' stroke='%2364748b' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 0.75rem center;
  padding-right: 2.25rem;
}

.warehouse-select:focus {
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

/* Stats row override for 3 columns */
.stats-3col {
  grid-template-columns: repeat(3, 1fr);
}

/* Place Order Button */
.card-header-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.btn-place-order {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.25rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.35);
}

.btn-place-order:disabled {
  background: #94a3b8;
  cursor: not-allowed;
  opacity: 0.7;
}

/* Table row states */
.row-recommended {
  background-color: #f0fdf4;
}

.row-recommended:hover {
  background-color: #dcfce7 !important;
}

.row-over-budget {
  opacity: 0.55;
  background-color: #f8fafc;
}

.row-over-budget:hover {
  background-color: #f1f5f9 !important;
}

.text-muted {
  color: #94a3b8;
}

/* Empty state */
.empty-state {
  padding: 3rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}
</style>
