<script setup>
import ApexChartAreaChart from '@/views/charts/apex-chart/ApexChartAreaChart.vue'
import axios from 'axios'
import { onMounted, ref } from 'vue'

const chartSeries = ref([])
const chartCategories = ref([])

const chartOptions = ref({
  chart: {
    type: 'area',
    height: 350,
    zoom: { enabled: false },
  },
  xaxis: {
    type: 'datetime', 
  },
  yaxis: [
    {
      title: { text: 'Weight (kg)' },
      min: 40,  
      max: 120, 
    },
    {
      opposite: true,
      title: { text: 'Fat (%)' },
      min: 0,
      max: 50,
    },
  ],
  tooltip: {
    shared: true,
    x: { format: 'dd MMM yyyy' },
  },
})

const fetchData = async () => {
  try {
    const res = await axios.get('https://api.fitcode.life/api/v1/test/data-2')
    const data = res.data.data

    const dates = Object.keys(data.weights)
      .map(d => new Date(d).getTime())
      .sort((a, b) => a - b)

    chartCategories.value = dates

    chartSeries.value = [
      {
        name: 'Weight',
        type: 'area',
        data: dates.map(date => [date, data.weights[new Date(date).toISOString().split('T')[0]]]),
      },
      {
        name: 'Fat %',
        type: 'area',
        data: dates.map(date => [date, data.fats[new Date(date).toISOString().split('T')[0]]]),
      },
    ]
  } catch (error) {
    console.error(error)
  }
}

onMounted(() => {
  fetchData()
})
</script>

<template>
  <VRow>
    <VCol cols="12">
      <VCard>
        <VCardItem class="d-flex justify-space-between">
          <VCardTitle>Weight & Fat Trend</VCardTitle>
        </VCardItem>
        <VCardText>
          <ApexChartAreaChart
            :series="chartSeries"
            :options="chartOptions"
          />
        </VCardText>
      </VCard>
    </VCol>
  </VRow>
</template>
