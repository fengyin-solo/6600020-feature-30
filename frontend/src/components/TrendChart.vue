<template>
  <v-chart v-if="chartOption" :option="chartOption" class="h-56" autoresize />
  <div v-else class="h-56 flex items-center justify-center text-gray-600 text-sm">开始采集后显示趋势</div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart } from 'echarts/charts'
import { GridComponent, TooltipComponent, LegendComponent } from 'echarts/components'
import VChart from 'vue-echarts'
import { useModbusStore } from '../store/modbus'
import type { EChartsOption } from 'echarts'
import type { Alarm } from '../types'

use([CanvasRenderer, LineChart, GridComponent, TooltipComponent, LegendComponent])

const store = useModbusStore()

function findNearestOnline(time: number, deviceId: string): boolean | null {
  const oh = store.onlineHistory[deviceId]
  if (!oh || !oh.time.length) return null
  let left = 0, right = oh.time.length - 1
  while (left <= right) {
    const mid = Math.floor((left + right) / 2)
    if (oh.time[mid] === time) return oh.online[mid]
    if (oh.time[mid] < time) left = mid + 1
    else right = mid - 1
  }
  if (right < 0) return oh.online[0]
  if (left >= oh.time.length) return oh.online[oh.online.length - 1]
  const diffLeft = time - oh.time[right]
  const diffRight = oh.time[left] - time
  return diffLeft <= diffRight ? oh.online[right] : oh.online[left]
}

function findAlarmsAtTime(time: number, deviceId: string): Alarm[] {
  const threshold = 5000
  return store.alarms.filter(a =>
    a.deviceId === deviceId && Math.abs(a.timestamp - time) <= threshold
  )
}

function alarmLevelColor(level: string): string {
  switch (level) {
    case 'critical': return '#ef4444'
    case 'warning': return '#eab308'
    default: return '#3b82f6'
  }
}

function alarmLevelText(level: string): string {
  switch (level) {
    case 'critical': return '严重'
    case 'warning': return '警告'
    default: return '信息'
  }
}

const chartOption = computed<EChartsOption | null>(() => {
  const dev = store.selectedDevice
  if (!dev) return null
  const colors = ['#f97316', '#22d3ee', '#a78bfa', '#34d399']
  const series: any[] = []
  dev.registers.forEach((reg, i) => {
    const key = `${dev.id}_${reg.address}`
    const hd = store.historyData[key]
    if (!hd || !hd.values.length) return
    series.push({
      name: reg.name,
      type: 'line',
      showSymbol: false,
      smooth: true,
      lineStyle: { color: colors[i % colors.length], width: 2 },
      data: hd.time.map((t, j) => [t, hd.values[j]])
    })
  })
  if (!series.length) return null
  return {
    tooltip: {
      trigger: 'axis',
      backgroundColor: 'rgba(17, 24, 39, 0.95)',
      borderColor: '#374151',
      textStyle: { color: '#e5e7eb', fontSize: 12 },
      formatter: (params: any) => {
        if (!Array.isArray(params) || !params.length) return ''
        const time = params[0].value[0]
        const deviceId = dev.id
        const online = findNearestOnline(time, deviceId)
        const alarmsAtTime = findAlarmsAtTime(time, deviceId)

        let html = `<div style="margin-bottom:8px;font-weight:bold;color:#9ca3af">
          ${new Date(time).toLocaleString()}
        </div>`

        params.forEach((p: any) => {
          html += `<div style="display:flex;align-items:center;gap:6px;margin:4px 0">
            <span style="width:10px;height:10px;border-radius:50%;background:${p.color}"></span>
            <span>${p.seriesName}:</span>
            <span style="font-weight:bold">${p.value[1]}</span>
          </div>`
        })

        html += `<div style="margin-top:8px;padding-top:8px;border-top:1px solid #374151">
          <div style="display:flex;align-items:center;gap:6px">
            <span style="width:8px;height:8px;border-radius:50%;background:${online === null ? '#6b7280' : online ? '#22c55e' : '#ef4444'}"></span>
            <span>设备状态:</span>
            <span style="font-weight:bold;color:${online === null ? '#6b7280' : online ? '#22c55e' : '#ef4444'}">
              ${online === null ? '未知' : online ? '在线' : '离线'}
            </span>
          </div>
        </div>`

        if (alarmsAtTime.length > 0) {
          html += `<div style="margin-top:8px;padding-top:8px;border-top:1px solid #374151">
            <div style="font-weight:bold;color:#f97316;margin-bottom:4px">⚠ 告警 (${alarmsAtTime.length})</div>`
          alarmsAtTime.slice(0, 3).forEach(a => {
            html += `<div style="font-size:11px;color:${alarmLevelColor(a.level)};margin:2px 0">
              [${alarmLevelText(a.level)}] ${a.message}
            </div>`
          })
          if (alarmsAtTime.length > 3) {
            html += `<div style="font-size:11px;color:#6b7280">... 还有 ${alarmsAtTime.length - 3} 条</div>`
          }
          html += `</div>`
        } else {
          html += `<div style="margin-top:4px">
            <div style="display:flex;align-items:center;gap:6px">
              <span style="color:#22c55e">✓</span>
              <span style="color:#6b7280">当时无告警</span>
            </div>
          </div>`
        }

        return html
      }
    },
    legend: { textStyle: { color: '#999' }, top: 0 },
    grid: { left: 50, right: 20, top: 30, bottom: 25 },
    xAxis: { type: 'value', axisLabel: { color: '#666', formatter: (v: number) => new Date(v).toLocaleTimeString() }, splitLine: { lineStyle: { color: '#1f2937' } } },
    yAxis: { type: 'value', axisLabel: { color: '#666' }, splitLine: { lineStyle: { color: '#1f2937' } } },
    series
  }
})
</script>
