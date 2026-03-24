<script setup lang="ts">
import SchemaForm from './components/SchemaForm.vue'
import { ref } from 'vue'

const schema = ref({
  type: "object",
  required: ["protocol", "port", "checkboxMulti", "checkboxSingle"],
  properties: {
    protocol: {
      type: "string",
      enum: ["tcp", "udp", "icmp"],
      title: "Protocol",
      span: 6
    },

    port: {
      type: "number",
      minimum: 1,
      maximum: 65535,
      title: "Port Number",
      span: 6
    },
    protocolsAllowed: {
      type: "string",
      title: "Allowed Protocols (Multi-Select)",
      options: [
        { label: "TCP/IP Protocol", value: "tcp" },
        { label: "UDP Protocol", value: "udp" },
        { label: "ICMP (Ping)", value: "icmp" },
        { label: "HTTP/HTTPS", value: "http" }
      ],
      multiple: true,
      span: 12
    },
    description: {
      type: "string",
      title: "Rule Description"
    },

    checkboxMulti: {
      type: "checkbox",
      title: "Multi Select Checkbox",
      options: [
        { label: "Option 1 (Value 1)", value: 1 },
        { label: "Option 2 (Value 2)", value: 2 },
        { label: "Option 3 (Value 3)", value: 3 }
      ],
      span: 6 
    },
    checkboxSingle: {
      type: "checkbox",
      title: "Single Select Checkbox (Radio)",
      options: [
        { label: "Choice A", value: "A" },
        { label: "Choice B", value: "B" },
        { label: "Choice C", value: "C" }
      ],
      span: 6,
      multiple: false
    },
    enabled: {
      type: "boolean",
      default: true,
      title: "Enabled Rule",
    },

  }
})

function handleSubmit(payload: any) {
  console.log('Submitted Payload:', payload)
  alert('Form submitted! Check console for payload.');
}
</script>

<template>
  <main class="app-container">
    <div class="header">
      <h1>Dynamic Form Setup</h1>
      <p>Configure a new form dynamically driven by a JSON Schema.</p>
    </div>
    
    <div class="form-wrapper">
      <SchemaForm 
        :schema="schema" 
        taskId="task_12345" 
        moduleName="firewall" 
        @submit="handleSubmit" 
      />
    </div>
  </main>
</template>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  color: #e2e8f0;
}

.header {
  text-align: center;
  margin-bottom: 3rem;
}

.header h1 {
  font-size: 2.5rem;
  background: linear-gradient(135deg, #60a5fa, #c084fc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 0.5rem;
}

.header p {
  color: #94a3b8;
  font-size: 1.1rem;
}

.form-wrapper {
  background: #1e293b;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5), 0 8px 10px -6px rgba(0, 0, 0, 0.3);
  border: 1px solid #334155;
}
</style>
