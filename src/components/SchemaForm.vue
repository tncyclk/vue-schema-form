<script setup lang="ts">
import { reactive, toRaw } from 'vue';

interface SchemaProperty {
  type: string;
  title?: string;
  enum?: (string | number)[];
  options?: { label: string; value: any }[];
  minimum?: number;
  maximum?: number;
  default?: any;
  multiple?: boolean;
  span?: number;
}

interface JsonSchema {
  type: string;
  required?: string[];
  properties: Record<string, SchemaProperty>;
}

const props = defineProps<{
  schema: JsonSchema;
  taskId: string;
  moduleName: string;
}>();

const emit = defineEmits<{
  (e: 'submit', payload: any): void;
}>();

const formData = reactive<Record<string, any>>({});
const errors = reactive<Record<string, string>>({});
const openDropdowns = reactive<Record<string, boolean>>({});

// Initialize default values
const initForm = () => {
  if (!props.schema?.properties) return;
  for (const [key, prop] of Object.entries(props.schema.properties)) {
    if (prop.default !== undefined) {
      formData[key] = prop.default;
    } else if (prop.type === 'boolean') {
      formData[key] = false;
    } else if (prop.type === 'checkbox') {
      formData[key] = (prop.enum || prop.options) ? (prop.multiple === false ? '' : []) : false;
    } else if (prop.enum || prop.options) {
      formData[key] = prop.multiple ? [] : (prop.options ? prop.options[0].value : prop.enum![0]);
    } else if (prop.type === 'string') {
      formData[key] = '';
    } else if (prop.type === 'number') {
      formData[key] = null;
    }
  }
};
initForm();

const validateField = (key: string, value: any, prop: SchemaProperty) => {
  // Required check
  const isRequired = props.schema.required?.includes(key);
  if (isRequired && (value === undefined || value === null || value === '' || (Array.isArray(value) && value.length === 0))) {
    return 'This field is required.';
  }

  // Skip type-specific checks if empty and not required
  if (value === undefined || value === null || value === '' || (Array.isArray(value) && value.length === 0)) return null;

  if (prop.type === 'number') {
    const num = Number(value);
    if (isNaN(num)) return 'Must be a valid number.';
    if (prop.minimum !== undefined && num < prop.minimum) {
      return `Minimum value is ${prop.minimum}.`;
    }
    if (prop.maximum !== undefined && num > prop.maximum) {
      return `Maximum value is ${prop.maximum}.`;
    }
  }

  if ((prop.enum || prop.options) && prop.type !== 'boolean') {
    const list = prop.options ? prop.options.map((o: any) => o.value) : prop.enum;
    if (list) {
      if (Array.isArray(value)) {
        const invalid = value.some((v: any) => !list.includes(v));
        if (invalid) return `Invalid option selected.`;
      } else if (value !== undefined && value !== null && value !== '') {
        if (!list.includes(value)) return `Invalid option selected.`;
      }
    }
  }

  return null;
};

const validateAll = () => {
  let isValid = true;
  for (const key of Object.keys(errors)) {
    delete errors[key];
  }

  if (!props.schema?.properties) return false;

  for (const [key, prop] of Object.entries(props.schema.properties)) {
    const err = validateField(key, formData[key], prop);
    if (err) {
      errors[key] = err;
      isValid = false;
    }
  }
  return isValid;
};

const onSubmit = () => {
  if (validateAll()) {
    const payload = {
      task_id: props.taskId,
      module: props.moduleName,
      params: toRaw(formData),
    };
    emit('submit', payload);
  }
};
</script>

<template>
  <form @submit.prevent="onSubmit" class="schema-form">
    <div 
      v-for="(prop, key) in schema.properties" 
      :key="key" 
      class="form-group"
      :class="{ 'has-error': !!errors[key] }"
      :style="{ gridColumn: prop.span ? `span ${prop.span}` : 'span 12' }"
    >
      <label :for="key.toString()">
        {{ prop.title || key }}
        <span v-if="schema.required?.includes(key.toString())" class="required">*</span>
      </label>

      <!-- Select Field -->
      <template v-if="(prop.enum || prop.options) && prop.type !== 'checkbox'">
        <!-- Native Select for Single -->
        <template v-if="!prop.multiple">
          <div class="input-wrapper select-wrapper">
            <select :id="key.toString()" v-model="formData[key]">
              <template v-if="prop.options">
                <option v-for="opt in prop.options" :key="opt.value.toString()" :value="opt.value">
                  {{ opt.label }}
                </option>
              </template>
              <template v-else>
                <option v-for="option in prop.enum" :key="option.toString()" :value="option">
                  {{ option }}
                </option>
              </template>
            </select>
            <div class="select-arrow">
              <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </div>
          </div>
        </template>

        <!-- Custom Dropdown for Multiple -->
        <template v-else>
          <div class="custom-dropdown" tabindex="0" @blur="openDropdowns[key] = false">
            <div class="dropdown-trigger" @click="openDropdowns[key] = !openDropdowns[key]">
              <span class="placeholder" v-if="!formData[key] || formData[key].length === 0">Select options...</span>
              <span class="selection-summary" v-else>{{ formData[key].length }} item(s) selected</span>
              <div class="select-arrow" :class="{ 'is-rotated': openDropdowns[key] }">
                <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
              </div>
            </div>
            <div class="dropdown-menu" v-show="openDropdowns[key]" @mousedown.prevent>
              <template v-if="prop.options">
                <label v-for="opt in prop.options" :key="opt.value.toString()" class="dropdown-item">
                  <input type="checkbox" :value="opt.value" v-model="formData[key]" class="dropdown-checkbox" />
                  <span>{{ opt.label }}</span>
                </label>
              </template>
              <template v-else>
                <label v-for="option in prop.enum" :key="option.toString()" class="dropdown-item">
                  <input type="checkbox" :value="option" v-model="formData[key]" class="dropdown-checkbox" />
                  <span>{{ option }}</span>
                </label>
              </template>
            </div>
          </div>
          <!-- Selected Chips -->
          <div class="selected-chips" v-if="Array.isArray(formData[key]) && formData[key].length > 0">
            <span class="chip" v-for="val in formData[key]" :key="val.toString()">
              {{ prop.options ? prop.options.find(o => o.value === val)?.label || val : val }}
              <span class="chip-remove" @click.stop="formData[key] = formData[key].filter(v => v !== val)">×</span>
            </span>
          </div>
        </template>
      </template>

      <!-- Boolean Field -->
      <template v-else-if="prop.type === 'boolean'">
        <label class="toggle-switch">
          <input type="checkbox" :id="key.toString()" v-model="formData[key]" />
          <span class="slider"></span>
        </label>
      </template>

      <!-- Checkbox Field (Classic or Group) -->
      <template v-else-if="prop.type === 'checkbox'">
        <template v-if="prop.enum || prop.options">
          <div class="checkbox-group">
            <template v-if="prop.options">
              <label v-for="opt in prop.options" :key="opt.value.toString()" class="checkbox-group-label" :for="key.toString() + '-' + opt.value.toString()">
                <input :type="prop.multiple === false ? 'radio' : 'checkbox'" :id="key.toString() + '-' + opt.value.toString()" :value="opt.value" v-model="formData[key]" class="classic-checkbox" />
                <span class="checkbox-text">{{ opt.label }}</span>
              </label>
            </template>
            <template v-else>
              <label v-for="option in prop.enum" :key="option.toString()" class="checkbox-group-label" :for="key.toString() + '-' + option.toString()">
                <input :type="prop.multiple === false ? 'radio' : 'checkbox'" :id="key.toString() + '-' + option.toString()" :value="option" v-model="formData[key]" class="classic-checkbox" />
                <span class="checkbox-text">{{ option }}</span>
              </label>
            </template>
          </div>
        </template>
        <template v-else>
          <div class="checkbox-wrapper">
            <input type="checkbox" :id="key.toString()" v-model="formData[key]" class="classic-checkbox" />
          </div>
        </template>
      </template>

      <!-- Number Field -->
      <template v-else-if="prop.type === 'number'">
        <div class="input-wrapper">
          <input 
            type="number" 
            :id="key.toString()" 
            v-model.number="formData[key]" 
            :min="prop.minimum" 
            :max="prop.maximum"
            placeholder="0"
          />
        </div>
      </template>

      <!-- String Field -->
      <template v-else>
        <div class="input-wrapper">
          <input 
            type="text" 
            :id="key.toString()" 
            v-model="formData[key]" 
            placeholder="Enter value"
          />
        </div>
      </template>

      <!-- Error Message -->
      <span v-if="errors[key]" class="error-msg">{{ errors[key] }}</span>
    </div>

    <div class="form-actions" style="grid-column: span 12;">
      <button type="submit" class="submit-btn">
        <span>Submit Request</span>
        <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M5 12H19M19 12L12 5M19 12L12 19" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </button>
    </div>
  </form>
</template>

<style scoped>
.schema-form {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

label {
  font-size: 0.9rem;
  font-weight: 500;
  color: #cbd5e1;
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.required {
  color: #ef4444;
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

input[type="text"],
input[type="number"],
select {
  width: 100%;
  background: #0f172a;
  border: 1px solid #334155;
  border-radius: 8px;
  color: #f8fafc;
  padding: 0.75rem 1rem;
  font-size: 1rem;
  transition: all 0.2s ease;
  outline: none;
  font-family: inherit;
}

input[type="text"]:focus,
input[type="number"]:focus,
select:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
}

.has-error input, .has-error select {
  border-color: #ef4444;
}

.has-error input:focus, .has-error select:focus {
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.2);
}

.select-wrapper select {
  appearance: none;
  padding-right: 2.5rem;
}

.select-arrow {
  position: absolute;
  right: 1rem;
  pointer-events: none;
  color: #94a3b8;
  width: 20px;
  height: 20px;
}

.custom-dropdown {
  position: relative;
  outline: none;
}

.dropdown-trigger {
  width: 100%;
  background: #0f172a;
  border: 1px solid #334155;
  border-radius: 8px;
  color: #f8fafc;
  padding: 0.75rem 1rem;
  font-size: 1rem;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.2s ease;
}

.custom-dropdown:focus .dropdown-trigger {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
  right: 0;
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 8px;
  padding: 0.5rem;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5);
  z-index: 50;
  max-height: 250px;
  overflow-y: auto;
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 0.75rem;
  cursor: pointer;
  border-radius: 4px;
  transition: background 0.15s ease;
}

.dropdown-item:hover {
  background: #334155;
}

.dropdown-checkbox {
  width: 1.15rem;
  height: 1.15rem;
  accent-color: #3b82f6;
  cursor: pointer;
}

.placeholder {
  color: #94a3b8;
}

.is-rotated {
  transform: rotate(180deg);
}

.selected-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 0.75rem;
}

.chip {
  background: rgba(59, 130, 246, 0.2);
  color: #60a5fa;
  padding: 0.25rem 0.75rem;
  border-radius: 16px;
  font-size: 0.85rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  border: 1px solid rgba(59, 130, 246, 0.3);
}

.chip-remove {
  cursor: pointer;
  font-weight: bold;
  font-size: 1.1rem;
  line-height: 1;
}
.chip-remove:hover {
  color: #eff6ff;
}

/* Toggle Switch */
.toggle-switch {
  position: relative;
  display: inline-block;
  width: 48px;
  height: 26px;
  margin-top: 0.25rem;
}

.toggle-switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0; left: 0; right: 0; bottom: 0;
  background-color: #334155;
  transition: .3s;
  border-radius: 26px;
}

.slider:before {
  position: absolute;
  content: "";
  height: 20px;
  width: 20px;
  left: 3px;
  bottom: 3px;
  background-color: white;
  transition: .3s;
  border-radius: 50%;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

input:checked + .slider {
  background-color: #3b82f6;
}

input:focus + .slider {
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.3);
}

input:checked + .slider:before {
  transform: translateX(22px);
}

.classic-checkbox {
  width: 1.25rem;
  height: 1.25rem;
  accent-color: #3b82f6;
  cursor: pointer;
}

.checkbox-wrapper {
  margin-top: 0.25rem;
}

.checkbox-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.checkbox-group-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  color: #f8fafc;
  font-size: 0.95rem;
  font-weight: normal;
}

.error-msg {
  color: #ef4444;
  font-size: 0.8rem;
  margin-top: 0.2rem;
}

.form-actions {
  margin-top: 1rem;
  padding-top: 1.5rem;
  border-top: 1px solid #334155;
  display: flex;
  justify-content: flex-end;
}

.submit-btn {
  background: linear-gradient(135deg, #3b82f6, #8b5cf6);
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.2s ease;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(99, 102, 241, 0.4);
}

.submit-btn:active {
  transform: translateY(0);
}

.submit-btn svg {
  width: 20px;
  height: 20px;
  transition: transform 0.2s;
}

.submit-btn:hover svg {
  transform: translateX(4px);
}
</style>
