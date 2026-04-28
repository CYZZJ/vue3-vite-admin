<template>
    <div class="bpmn-editor-wrapper">
        <!-- 流程画布 -->
        <div id="bpmn-container" class="bpmn-canvas"></div>

        <!-- 右侧属性编辑面板 -->
        <div class="property-panel" v-if="selectedElement">
            <h3>节点属性配置</h3>

            <div class="form-group">
                <label>节点 ID</label>
                <el-input v-model="nodeId" @input="updateNodeInfo" />
            </div>

            <div class="form-group">
                <label>节点名称</label>
                <el-input v-model="nodeName" @input="updateNodeInfo" />
            </div>

            <div class="form-group">
                <label>节点描述</label>
                <el-input v-model="nodeDesc" type="textarea" :rows="3" @input="updateNodeInfo" />
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import BpmnModeler from 'bpmn-js/lib/Modeler'
import 'bpmn-js/dist/assets/diagram-js.css'
import 'bpmn-js/dist/assets/bpmn-font/css/bpmn.css'

// ==================== 固定变量 ====================
let bpmnModeler: any = null
let modeling: any = null
let bpmnFactory: any = null

// 选中的节点
const selectedElement = ref<any>(null)

// 节点表单（固定名称，绝不修改）
const nodeId = ref('')
const nodeName = ref('')
const nodeDesc = ref('')
// ==================================================

onMounted(() => {
    setTimeout(initBpmnModeler, 100)
})

// 初始化 BPMN 编辑器（固定函数名）
async function initBpmnModeler() {
    const container = document.getElementById('bpmn-container')
    if (!container) return

    // 固定实例名
    bpmnModeler = new BpmnModeler({
        container: container,
    })

    // 获取核心模块（固定名称）
    modeling = bpmnModeler.get('modeling')  // 模型化模块
    bpmnFactory = bpmnModeler.get('bpmnFactory') // 元素工厂模块

    // 监听节点点击
    bpmnModeler.on('element.click', (event: any) => {
        const element = event.element
        if (element && element.businessObject) {
            loadNodeInfo(element)
        }
    })

    // 你提供的稳定 XML（固定）
    const xml = `<?xml version="1.0" encoding="UTF-8"?>
        <bpmn2:definitions xmlns:bpmn2="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" id="sample-diagram" targetNamespace="http://bpmn.io/schema/bpmn" xsi:schemaLocation="http://www.omg.org/spec/BPMN/20100524/MODEL BPMN20.xsd">
          <bpmn2:process id="process1567044459787" name="流程1567044459787">
            <bpmn2:documentation>描述</bpmn2:documentation>
            <bpmn2:startEvent id="StartEvent_1" name="开始"/>
          </bpmn2:process>
          <bpmndi:BPMNDiagram id="BPMNDiagram_1">
            <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="process1567044459787">
              <bpmndi:BPMNShape id="_BPMNShape_StartEvent_2" bpmnElement="StartEvent_1">
                <dc:Bounds x="184" y="64" width="36" height="36"/>
                <bpmndi:BPMNLabel>
                  <dc:Bounds x="191" y="40" width="22" height="14"/>
                </bpmndi:BPMNLabel>
              </bpmndi:BPMNShape>
            </bpmndi:BPMNPlane>
          </bpmndi:BPMNDiagram>
        <processType id="test"/></bpmn2:definitions>`

    try {
        await bpmnModeler.importXML(xml)
        bpmnModeler.get('canvas').zoom('fit-viewport')
        console.log('✅ BPMN 初始化成功')
    } catch (err) {
        console.error('❌ BPMN 初始化失败', err)
    }
}

// 加载节点信息到表单（固定函数）
function loadNodeInfo(element: any) {
    console.log("---element----",element);

    selectedElement.value = element
    const bo = element.businessObject

    nodeId.value = bo.id || ''
    nodeName.value = bo.name || ''
    nodeDesc.value = bo.documentation?.[0]?.text || ''
}

// 更新节点信息（核心：编辑后同步到流程图）
function updateNodeInfo() {
    if (!selectedElement.value) return

    const element = selectedElement.value
    const bo = element.businessObject

    // 更新 ID
    if (nodeId.value !== bo.id) {
        bo.id = nodeId.value
    }

    // 更新名称
    modeling.updateLabel(element, nodeName.value)
    bo.name = nodeName.value

    // 更新描述
    if (nodeDesc.value) {
        const documentation = bpmnFactory.create('bpmn:Documentation', {
            text: nodeDesc.value,
        })// BPMN 规范要求 documentation 是一个数组
        bo.documentation = [documentation]
    } else {
        bo.documentation = []
    }
    console.log("更新=======",element);
    
    // 刷新
    modeling.updateProperties(element, {})
}

onUnmounted(() => {
    if (bpmnModeler) bpmnModeler.destroy()
})
</script>

<style scoped>
/* 固定样式类名 */
.bpmn-editor-wrapper {
    display: flex;
    width: 100%;
    height: 750px;
    border: 1px solid #e4e7ed;
    background: #fff;
}

.bpmn-canvas {
    flex: 1;
    height: 100%;
}

.property-panel {
    width: 290px;
    border-left: 1px solid #e4e7ed;
    padding: 20px;
    background: #fbfbfb;
    overflow-y: auto;
}

.property-panel h3 {
    margin: 0 0 15px 0;
    font-size: 16px;
    color: #333;
}

.form-group {
    margin-bottom: 18px;
}

.form-group label {
    display: block;
    margin-bottom: 6px;
    font-size: 14px;
    color: #666;
}
</style>