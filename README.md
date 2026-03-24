# Vue Schema Form

A high-performance, minimalist, and dynamic Schema-Driven UI form component designed for Vue 3 with the Composition API and Vite. It effortlessly turns JSON Schema into beautiful, robust, and highly interactive forms without heavy dependencies.

## ✨ Features

- **Schema-Driven UI:** Generate fully functional forms directly from JSON schemas.
- **Advanced Grid Layouts:** Easily place fields side-by-side using the built-in 12-column CSS grid system via the `span` property (e.g., `span: 6` for 50% width).
- **Custom Multi-Select Dropdowns:** Gorgeous custom-built multi-select dropdowns with auto-generated chips and inline element removal.
- **Checkbox Groups:** Advanced smart checkbox properties allowing single select (styled as native radios) or multi-select arrays out of the box.
- **Custom Option Labels:** Map complex display labels to backend IDs instantly using the `{ label, value }` format within `options`.
- **Native Validation:** Cleanly handles `required` fields, numeric limits (`minimum`, `maximum`), valid array selections, and reactive error states.
- **API Ready:** Submits highly structured, clean payloads including module context (`taskId`, `moduleName`) perfect for automated backend RPC structures.
- **TypeScript Support:** Written with full type safety via native Vue interfaces.

## 🚀 Quick Setup

Ensure you have Node.js installed.

```bash
# Install dependencies
npm install

# Start the Vite development server
npm run dev
```

## 📖 Usage

Import the schema component into your project and supply the JSON Schema payload.

```vue
<script setup lang="ts">
import { ref } from 'vue'
import SchemaForm from './components/SchemaForm.vue'

const schema = ref({
  type: "object",
  required: ["protocol", "port"],
  properties: {
    protocol: {
      type: "string",
      title: "Protocol",
      enum: ["tcp", "udp", "http"],
      span: 6 // Leverages 50% width on the grid
    },
    port: {
      type: "number",
      title: "Port Number",
      minimum: 1,
      maximum: 65535,
      span: 6
    },
    protocolsAllowed: {
      type: "string",
      title: "Allowed Protocols (Multi-Select)",
      options: [
        { label: "TCP/IP Protocol", value: "tcp" },
        { label: "UDP Protocol", value: "udp" },
        { label: "HTTP/HTTPS", value: "http" }
      ],
      multiple: true,
      span: 12
    }
  }
})

function handleSubmit(payload: any) {
  console.log("Submitted Form Payload:", payload);
}
</script>

<template>
  <SchemaForm 
    :schema="schema" 
    taskId="task_001" 
    moduleName="system_config" 
    @submit="handleSubmit" 
  />
</template>
```

## 🎨 Schema Extensions

To provide better UI/UX, `vue-schema-form` extends traditional JSON Schema with a few powerful properties:

* **`span`**: Adjusts the CSS grid width out of 12 columns. (e.g. `span: 4` makes it 33% width).
* **`options`**: Allows defining separate labels and values for Checkboxes and Dropdowns: `options: [{ label: "Display Name", value: "backend_val" }]`.
* **`multiple`**: Can be set to `true` or `false`. Checkboxes with `multiple: false` act as single-choice radio buttons. Dropdowns with `multiple: true` become elegant custom interactive multi-select menus with beautiful visual chips.
* **`type: "checkbox"`**: Maps fields automatically to standard boolean switches or multiple checklist groups based on configuration.

## 🛠 Building for Production

```bash
npm run build
```

This will bundle the app natively using Vite into the `dist` folder.
