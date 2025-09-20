/* stylelint-disable liberty/use-logical-spec */
/* stylelint-disable order/properties-order */
/* stylelint-disable liberty/use-logical-spec */
<script setup>
import WeightFatTrendChart from '@/views/dashboards/crm/WeightFatTrendChart.vue'
import axios from 'axios'
import { onMounted, ref } from 'vue'

const cards = ref([])

onMounted(async () => {
  try {
    const response = await axios.get('https://api.fitcode.life/api/v1/test/data-1')
    if (response.data.success) {
      cards.value = response.data.data
    }
  } catch (error) {
    console.error('Error fetching data:', error)
  }
})
</script>

<template>
  <VRow
    class="match-height"
    dense
  >
    <VCol
      v-for="(card, index) in cards"
      :key="index"
      cols="12"
      sm="6"
      md="4"
      lg="2"
    >
      <VCard class="card">
        <VCardTitle class="d-flex align-center card-title">
          <VIcon
            :color="card.color"
            class="me-2"
          >
            {{ card.icon }}
          </VIcon>
          <span class="title-text">{{ card.title }}</span>
        </VCardTitle>
        <VCardText class="card-text">
          <div class="text-h5 font-weight-bold">
            {{ card.currentValue }} {{ card.unit }}
          </div>
          <div :class="`text-${card.differenceValue >= 0 ? 'success' : 'error'}`">
            {{ card.differenceValue >= 0 ? '+' : '' }}{{ card.differenceValue }}
          </div>
        </VCardText>
      </VCard>
    </VCol>

    <VCol cols="12">
      <WeightFatTrendChart />
    </VCol>
  </VRow>
</template>

<style scoped>
.card {
  border-radius: 8px;
  background-color: #fff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 10%);
  transition: transform 0.2s ease-in-out;
}

.card:hover {
  transform: translateY(-4px);
}

.card-title {
  display: flex;
  overflow: hidden;
  flex-wrap: nowrap;
  align-items: center;
  /* stylelint-disable-next-line liberty/use-logical-spec */
  padding: 12px 16px;
}

.title-text {
  overflow: hidden;
  /* stylelint-disable-next-line liberty/use-logical-spec */
  max-width: 100%;
  font-size: 1rem;
  font-weight: 500;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.card-text {
  /* stylelint-disable-next-line liberty/use-logical-spec */
  padding: 12px 16px;
}

.text-h5 {
  color: #1a1a1a;
  font-size: 1.5rem;
}

.text-success {
  color: #28a745;
}

.text-error {
  color: #dc3545;
}

.me-2 {
  /* stylelint-disable-next-line liberty/use-logical-spec */
  margin-right: 8px;
}

@media (prefers-color-scheme: dark) {
  .card {
    background-color: #2a2a2a;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 30%);
  }

  .text-h5 {
    color: #e0e0e0;
  }

  .title-text {
    color: #e0e0e0;
  }
}
</style>
