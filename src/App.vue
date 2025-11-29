<script setup lang="ts">
import { ref } from 'vue'
import { DxDiagram, DxNodes, DxEdges, DxEditing, DxDefaultItemProperties } from 'devextreme-vue/diagram'

const nodes = ref([
  { id: 1, text: 'Start', type: 'terminator', left: 50, top: 120, width: 120, height: 50, style: { fill: '#e3f2fd', stroke: '#2196f3' }, textStyle: { 'font-weight': '600', fill: '#0d47a1' } },
  { id: 2, text: 'Process', type: 'process', left: 250, top: 120, width: 140, height: 70, style: { fill: '#f1f8e9', stroke: '#689f38' }, textStyle: { 'font-weight': '600', fill: '#33691e' } },
  { id: 3, text: 'End', type: 'terminator', left: 470, top: 120, width: 120, height: 50, style: { fill: '#ffebee', stroke: '#e53935' }, textStyle: { 'font-weight': '600', fill: '#b71c1c' } }
])

const edges = ref([
  { id: 1, from: 1, to: 2, text: '' },
  { id: 2, from: 2, to: 3, text: '' }
])

const selectedNodeId = ref<number | null>(null)

function onSelectionChanged(e: any) {
  const node = e.items?.[0]
  selectedNodeId.value = node?.key ?? null
}

function addNode() {
  const id = nodes.value.length + 1
  nodes.value.push({
    id,
    text: `Node ${id}`,
    type: 'rectangle',
    left: 50 + id * 80,
    top: 320,
    width: 120,
    height: 60,
    style: { fill: '#fff8e1', stroke: '#ffa000' },
    textStyle: { 'font-weight': '500', fill: '#ff6f00' }
  })
  edges.value.push({ id: edges.value.length + 1, from: id - 1, to: id, text: '' })
}

function resizeSelected(deltaW: number, deltaH: number) {
  const id = selectedNodeId.value
  if (id == null) return
  const n = nodes.value.find(n => n.id === id)
  if (!n) return
  n.width = Math.max(60, (n.width ?? 100) + deltaW)
  n.height = Math.max(40, (n.height ?? 50) + deltaH)
}
</script>

<template>
  <DxDiagram :height="700" :readOnly="false" :showGrid="true" :snapToGrid="true" :onSelectionChanged="onSelectionChanged">
    <DxDefaultItemProperties
      :shapeMinWidth="80"
      :shapeMinHeight="40"
      :shapeMaxWidth="240"
      :shapeMaxHeight="140"
      :style="{ 'stroke-width': '2px', stroke: '#888', fill: '#f5f5f5' }"
      :textStyle="{ 'font-weight': '600', fill: '#333' }"
    />
    <DxNodes
      :dataSource="nodes"
      keyExpr="id"
      textExpr="text"
      typeExpr="type"
      leftExpr="left"
      topExpr="top"
      widthExpr="width"
      heightExpr="height"
      styleExpr="style"
      textStyleExpr="textStyle"
      :autoSizeEnabled="false"
    />
    <DxEdges
      :dataSource="edges"
      keyExpr="id"
      fromExpr="from"
      toExpr="to"
      textExpr="text"
    />
    <DxEditing
      :allowAddShape="true"
      :allowDeleteShape="true"
      :allowChangeConnection="true"
      :allowMoveShape="true"
      :allowResizeShape="true"
    />
  </DxDiagram>
  <div class="controls">
    <button @click="addNode">Add Node</button>
    <button @click="resizeSelected(20, 0)">W +20</button>
    <button @click="resizeSelected(-20, 0)">W -20</button>
    <button @click="resizeSelected(0, 10)">H +10</button>
    <button @click="resizeSelected(0, -10)">H -10</button>
    <div>Selected: {{ selectedNodeId ?? 'none' }}</div>
  </div>
</template>

<style scoped>
.controls {
  margin-top: 16px;
  display: flex;
  gap: 8px;
  align-items: center;
  flex-wrap: wrap;
}
</style>
