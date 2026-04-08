<script setup>
import { use } from 'echarts/core'
import VChart from 'vue-echarts'
import {
  CanvasRenderer
} from 'echarts/renderers'
import {
  LineChart
} from 'echarts/charts'
import {
  TitleComponent,
  TooltipComponent,
  GridComponent,
  LegendComponent
} from 'echarts/components'
import { UniversalTransition } from 'echarts/features'

use([
  CanvasRenderer,
  LineChart,
  TitleComponent,
  TooltipComponent,
  GridComponent,
  LegendComponent,
  UniversalTransition
])

const chartOptions = {
  title: {
    text: 'ECharts 선 그래프',
    left: 'center'
  },
  tooltip: {
    trigger: 'axis'
  },
  legend: {
    top: 40,
    data: ['판매량']
  },
  grid: {
    left: '10%',
    right: '10%',
    bottom: '15%',
    containLabel: true
  },
  xAxis: {
    type: 'category',
    boundaryGap: false,
    data: ['월', '화', '수', '목', '금', '토', '일']
  },
  yAxis: {
    type: 'value'
  },
  series: [
    {
      name: '판매량',
      type: 'line',
      smooth: true,
      data: [120, 200, 150, 80, 70, 110, 130],
      lineStyle: {
        width: 3
      },
      symbol: 'circle',
      symbolSize: 8,
      areaStyle: {}
    }
  ]
}
</script>

<template>
  <div class="app-shell">
    <header>
      <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />
      <div class="wrapper">
        <h1>ECharts 선 그래프 예시</h1>
        <p>Vue 3 + ECharts를 사용한 간단한 라인 차트입니다.</p>
      </div>
    </header>

    <main>
      <section class="chart-card">
        <VChart :option="chartOptions" class="line-chart" />
      </section>
    </main>
  </div>
</template>

<style scoped>
.app-shell {
  max-width: 1000px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.logo {
  width: 96px;
  height: 96px;
}

.wrapper {
  max-width: 720px;
}

.chart-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  padding: 1.5rem;
}

.line-chart {
  width: 100%;
  min-height: 420px;
}
</style>
