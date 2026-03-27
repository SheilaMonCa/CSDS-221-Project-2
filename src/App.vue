<template>
  <v-app>
    <v-app-bar color="#1976D2" density="compact" elevation="4">
      <v-spacer></v-spacer>

      <v-app-bar-title class="text-white">
        <div class="d-flex align-center justify-center">
          <v-icon start size="small">mdi-menu</v-icon>
          <span class="ml-2">FRAMEWORKS</span>
        </div>
      </v-app-bar-title>

      <v-spacer></v-spacer>

      <v-btn
        color="#1976D2"
        variant="elevated"
        class="text-white mr-4"
        @click="openAddDialog"
        style="text-transform: uppercase; font-weight: bold"
      >
        <v-icon start>mdi-plus-circle</v-icon>
        ADD
      </v-btn>
    </v-app-bar>

    <v-main>
      <v-container>
        <v-data-table :headers="headers" :items="tasks" class="elevation-1">
          <template v-slot:item.isComplete="{ item }">
            <div class="d-flex justify-center">
              <v-checkbox
                v-model="item.isComplete"
                hide-details
                density="compact"
              ></v-checkbox>
            </div>
          </template>

          <template v-slot:item.action="{ item }">
            <div class="d-flex flex-column align-center py-2">
              <v-btn
                v-if="!item.isComplete"
                color="#1976D2"
                size="small"
                class="text-white mb-1 font-weight-bold"
                style="width: 100px; min-height: 32px"
                @click="openEditDialog(item)"
              >
                <v-icon start size="16">mdi-pencil-box-outline</v-icon>
                UPDATE
              </v-btn>

              <v-btn
                color="#F44336"
                size="small"
                class="text-white font-weight-bold"
                style="width: 100px; min-height: 32px"
                @click="deleteTask(item)"
              >
                <v-icon start size="16">mdi-close-circle-outline</v-icon>
                DELETE
              </v-btn>
            </div>
          </template>
        </v-data-table>
      </v-container>
    </v-main>

    <TaskDialog
      :show="dialog.show"
      :editData="dialog.editData"
      :existingTitles="tasks.map((t) => t.title)"
      @close="dialog.show = false"
      @save="handleSave"
    />
    <v-snackbar
      v-model="snackbar.show"
      :color="snackbar.color"
      location="bottom right"
      elevation="24"
      timeout="3000"
    >
      <div class="d-flex align-center">
        <v-icon start icon="mdi-check-circle" class="mr-2"></v-icon>
        {{ snackbar.text }}
      </div>

      <template v-slot:actions>
        <v-btn variant="text" @click="snackbar.show = false"> Close </v-btn>
      </template>
    </v-snackbar>
  </v-app>
</template>

<script setup>
import { ref } from 'vue';
import TaskDialog from './components/TaskDialog.vue';

// USE#104: Table Headers
const headers = [
  { title: 'Task', key: 'title', align: 'center' },
  { title: 'Description', key: 'description', align: 'center' },
  { title: 'Deadline', key: 'deadline', align: 'center' },
  { title: 'Priority', key: 'priority', align: 'center' },
  { title: 'Is Complete', key: 'isComplete', align: 'center' },
  { title: 'Action', key: 'action', align: 'center', sortable: false },
];

const tasks = ref([]);
const snackbar = ref({ show: false, text: '', color: 'success' });
const dialog = ref({ show: false, editData: null });

// USE#122: Logic to open dialog for a New Task
const openAddDialog = () => {
  dialog.value = { show: true, editData: null };
};

// USE#115: Logic to open dialog for Updating a Task
const openEditDialog = (item) => {
  dialog.value = { show: true, editData: item };
};

// USE#110 & USE#107: Handle Add/Update logic from Dialog
const handleSave = (taskData) => {
  if (dialog.value.editData) {
    // Update existing task
    const index = tasks.value.findIndex((t) => t.title === taskData.title);
    if (index !== -1) {
      tasks.value[index] = taskData;
      showNotification('The task was updated successfully'); // USE#107
    }
  } else {
    // Add new task
    tasks.value.push(taskData);
    showNotification('The task was added successfully'); // USE#110
  }
  dialog.value.show = false;
};

// USE#108: Successful Delete logic
const deleteTask = (item) => {
  const index = tasks.value.indexOf(item);
  if (index > -1) {
    tasks.value.splice(index, 1);
    showNotification('The task was deleted successfully'); // USE#108
  }
};

const showNotification = (message) => {
  snackbar.value.text = message;
  snackbar.value.show = true;
};
</script>
