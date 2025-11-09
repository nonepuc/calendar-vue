<template>
  <div class="calendar">
    <div class="calendar-header">
      <button class="nav-button" @click="previousMonth" aria-label="Previous month">
        ◀
      </button>
      <div class="current-month">
        {{ currentMonthName }} {{ currentYear }}
      </div>
      <button class="nav-button" @click="nextMonth" aria-label="Next month">
        ▶
      </button>
    </div>

    <div class="calendar-weekdays">
      <div 
        v-for="day in weekdayNames" 
        :key="day" 
        class="weekday"
      >
        {{ day }}
      </div>
    </div>

    <div class="calendar-days">
      <div
        v-for="(day, index) in calendarDays"
        :key="index"
        class="day-cell"
        :class="{
          'other-month': !day.isCurrentMonth,
          'selected': day.isSelected,
          'today': day.isToday
        }"
        @click="selectDate(day)"
      >
        {{ day.date }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue';

const props = defineProps({
  // Дата в формате год-месяц-день
  initialDate: {
    type: String,
    default: null
  },
  language: {
    type: String,
    default: 'en',
    validator: (value) => ['en', 'ru'].includes(value)
  }
});

const emit = defineEmits(['date-selected']);

const currentMonth = ref(null);
const currentYear = ref(null);
const selectedDate = ref(null);

const locales = {
  en: {
    months: [
      'January', 'February', 'March', 'April', 'May', 'June',
      'July', 'August', 'September', 'October', 'November', 'December'
    ],
    weekdays: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
  },
  ru: {
    months: [
      'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
      'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
    ],
    weekdays: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']
  }
};

const currentMonthName = computed(() => {
  return locales[props.language].months[currentMonth.value];
});

const weekdayNames = computed(() => {
  return locales[props.language].weekdays;
});

const calendarDays = computed(() => {
  const days = [];
  const firstDay = new Date(currentYear.value, currentMonth.value, 1);
  const lastDay = new Date(currentYear.value, currentMonth.value + 1, 0);
  const prevLastDay = new Date(currentYear.value, currentMonth.value, 0);
  
  const firstDayWeek = (firstDay.getDay() + 6) % 7;
  const lastDateNum = lastDay.getDate();
  const prevLastDateNum = prevLastDay.getDate();

  for (let i = firstDayWeek - 1; i >= 0; i--) {
    days.push({
      date: prevLastDateNum - i,
      isCurrentMonth: false,
      isSelected: false,
      isToday: false,
      fullDate: new Date(currentYear.value, currentMonth.value - 1, prevLastDateNum - i)
    });
  }

  const today = new Date();
  for (let i = 1; i <= lastDateNum; i++) {
    const fullDate = new Date(currentYear.value, currentMonth.value, i);
    const isToday = 
      fullDate.getDate() === today.getDate() &&
      fullDate.getMonth() === today.getMonth() &&
      fullDate.getFullYear() === today.getFullYear();
    
    const isSelected = selectedDate.value &&
      fullDate.getDate() === selectedDate.value.getDate() &&
      fullDate.getMonth() === selectedDate.value.getMonth() &&
      fullDate.getFullYear() === selectedDate.value.getFullYear();

    days.push({
      date: i,
      isCurrentMonth: true,
      isSelected: isSelected,
      isToday: isToday,
      fullDate: fullDate
    });
  }

  const remainingDays = 42 - days.length;
  for (let i = 1; i <= remainingDays; i++) {
    days.push({
      date: i,
      isCurrentMonth: false,
      isSelected: false,
      isToday: false,
      fullDate: new Date(currentYear.value, currentMonth.value + 1, i)
    });
  }

  return days;
});

const previousMonth = () => {
  if (currentMonth.value === 0) {
    currentMonth.value = 11;
    currentYear.value--;
  } else {
    currentMonth.value--;
  }
};

const nextMonth = () => {
  if (currentMonth.value === 11) {
    currentMonth.value = 0;
    currentYear.value++;
  } else {
    currentMonth.value++;
  }
};

const selectDate = (day) => {
  if (!day.isCurrentMonth) {
    if (day.fullDate < new Date(currentYear.value, currentMonth.value, 1)) {
      previousMonth();
    } else {
      nextMonth();
    }
  }
  
  selectedDate.value = day.fullDate;
  
  const year = day.fullDate.getFullYear();
  const month = String(day.fullDate.getMonth() + 1).padStart(2, '0');
  const date = String(day.fullDate.getDate()).padStart(2, '0');
  const formattedDate = `${year}-${month}-${date}`;
  
  emit('date-selected', formattedDate);
};

const initializeDate = () => {
  let dateToUse;
  
  if (props.initialDate) {
    const parts = props.initialDate.split('-');
    if (parts.length === 3) {
      dateToUse = new Date(
        parseInt(parts[0]), 
        parseInt(parts[1]) - 1, 
        parseInt(parts[2])
      );
    } else {
      dateToUse = new Date();
    }
  } else {
    dateToUse = new Date();
  }

  currentMonth.value = dateToUse.getMonth();
  currentYear.value = dateToUse.getFullYear();
  selectedDate.value = dateToUse;
};

onMounted(() => {
  initializeDate();
});

watch(() => props.initialDate, () => {
  initializeDate();
});
</script>

<style scoped>
.calendar {
  width: 350px;
  font-family: Arial, sans-serif;
  background: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.nav-button {
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  padding: 8px 12px;
  color: #333;
  transition: background-color 0.2s;
  border-radius: 4px;
}

.nav-button:hover {
  background-color: #f5f5f5;
}

.current-month {
  font-size: 16px;
  font-weight: 600;
  color: #333;
}

.calendar-weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  margin-bottom: 8px;
}

.weekday {
  text-align: center;
  font-size: 12px;
  font-weight: 600;
  color: #666;
  padding: 8px 0;
}

.calendar-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}

.day-cell {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.2s;
  color: #333;
}

.day-cell:hover {
  background-color: #f0f0f0;
}

.day-cell.other-month {
  color: #ccc;
}

.day-cell.selected {
  background-color: #4fc3f7;
  color: #fff;
  font-weight: 600;
}

.day-cell.today {
  border: 2px solid #4fc3f7;
}

.day-cell.selected.today {
  border: none;
}
</style>
