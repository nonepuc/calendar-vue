<template>
  <div class="app">
    <h1>Vue Calendar Component</h1>
    
    <div class="examples">
      <div class="example-section">
        <h2>Календарь по умолчанию (English)</h2>
        <Calendar 
          @date-selected="onDateSelected1"
          language="en"
        />
        <div v-if="selectedDate1" class="selected-date">
          <strong>Выбрана дата:</strong> {{ selectedDate1 }}
        </div>
      </div>
      <div class="example-section">
        <h2>Календарь с начальной датой (Русский)</h2>
        <Calendar 
          :initial-date="initialDate2"
          @date-selected="onDateSelected2"
          language="ru"
        />
        <div v-if="selectedDate2" class="selected-date">
          <strong>Выбрана дата:</strong> {{ selectedDate2 }}
        </div>
      </div>
      <div class="example-section">
        <h2>Интерактивный календарь</h2>
        <div class="controls">
          <button @click="setToday">Сегодня</button>
          <button @click="setCustomDate">10 июля 2018</button>
          <button @click="toggleLanguage">
            Язык: {{ currentLanguage === 'ru' ? 'Русский' : 'English' }}
          </button>
        </div>
        <Calendar 
          :initial-date="initialDate3"
          @date-selected="onDateSelected3"
          :language="currentLanguage"
        />
        <div v-if="selectedDate3" class="selected-date">
          <strong>Выбрана дата:</strong> {{ selectedDate3 }}
        </div>
      </div>
    </div>

    <div class="code-example">
      <h2>Пример использования:</h2>
      <pre><code>&lt;template&gt;
  &lt;Calendar 
    initial-date="2018-07-10"
    language="ru"
    @date-selected="handleDateSelect"
  /&gt;
&lt;/template&gt;

&lt;script setup&gt;
import Calendar from './components/Calendar.vue';

const handleDateSelect = (date) => {
  console.log('Выбрана дата:', date);
};
&lt;/script&gt;</code></pre>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import Calendar from './components/Calendar.vue';

const selectedDate1 = ref(null);
const selectedDate2 = ref(null);
const selectedDate3 = ref(null);
const initialDate2 = ref('2018-07-10');
const initialDate3 = ref(null);
const currentLanguage = ref('ru');

const onDateSelected1 = (date) => {
  selectedDate1.value = date;
};

const onDateSelected2 = (date) => {
  selectedDate2.value = date;
};

const onDateSelected3 = (date) => {
  selectedDate3.value = date;
};

const setToday = () => {
  const today = new Date();
  const year = today.getFullYear();
  const month = String(today.getMonth() + 1).padStart(2, '0');
  const date = String(today.getDate()).padStart(2, '0');
  initialDate3.value = `${year}-${month}-${date}`;
};

const setCustomDate = () => {
  initialDate3.value = '2018-07-10';
};

const toggleLanguage = () => {
  currentLanguage.value = currentLanguage.value === 'ru' ? 'en' : 'ru';
};
</script>

<style scoped>
.app {
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px;
}

h1 {
  color: #333;
  margin-bottom: 40px;
  text-align: center;
  font-size: 32px;
}

.examples {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-bottom: 40px;
}

.example-section {
  background: white;
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.example-section h2 {
  font-size: 18px;
  margin-bottom: 20px;
  color: #666;
  font-weight: 600;
}

.controls {
  margin-bottom: 20px;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.controls button {
  padding: 8px 16px;
  border: 1px solid #4fc3f7;
  background: white;
  color: #4fc3f7;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.controls button:hover {
  background: #4fc3f7;
  color: white;
}

.selected-date {
  margin-top: 15px;
  padding: 12px;
  background: #e3f2fd;
  border-radius: 4px;
  font-size: 14px;
  color: #333;
}

.selected-date strong {
  color: #1976d2;
}

.code-example {
  background: white;
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.code-example h2 {
  font-size: 20px;
  margin-bottom: 15px;
  color: #333;
}

.code-example pre {
  background: #f5f5f5;
  padding: 20px;
  border-radius: 4px;
  overflow-x: auto;
  margin: 0;
}

.code-example code {
  font-family: 'Courier New', monospace;
  font-size: 14px;
  line-height: 1.6;
  color: #333;
}
</style>
