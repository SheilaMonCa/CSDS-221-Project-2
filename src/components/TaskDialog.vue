<template>
  <v-dialog v-model="internalShow" max-width="300px" persistent>
    <v-card>
      <v-card-title class="d-flex align-center bg-primary text-white py-2">
        <v-icon start>
          {{ isEdit ? 'mdi-pencil' : 'mdi-plus-circle' }}
        </v-icon>
        <span class="text-subtitle-1 font-weight-bold">
          {{ isEdit ? 'Edit Task' : 'Add Task' }}
        </span>
      </v-card-title>

      <v-card-text class="mt-4 pb-0">
        <v-form ref="form">
          <v-text-field
            v-if="!isEdit"
            v-model="task.title"
            label="Title"
            placeholder="Title"
            :rules="[rules.required, rules.unique]"
            variant="outlined"
            density="compact"
            class="mb-4"
          ></v-text-field>

          <v-text-field
            v-model="task.description"
            label="Description"
            placeholder="Description"
            :rules="[rules.required]"
            variant="outlined"
            density="compact"
            class="mb-4"
          ></v-text-field>

          <v-menu
            v-model="datePickerMenu"
            :close-on-content-click="false"
            transition="scale-transition"
            min-width="auto"
            location="center"
          >
            <template v-slot:activator="{ props }">
              <v-text-field
                v-model="task.deadline"
                label="Deadline"
                readonly
                v-bind="props"
                :rules="[rules.required]"
                variant="outlined"
                density="compact"
                append-inner-icon="mdi-calendar"
                class="mb-4"
              ></v-text-field>
            </template>
            <v-date-picker
              v-model="selectedDate"
              @update:model-value="formatDate"
              hide-header
            ></v-date-picker>
          </v-menu>

          <p class="text-caption mb-1">Priority</p>
          <v-radio-group
            v-model="task.priority"
            inline
            :rules="[rules.required]"
            class="mt-0"
          >
            <div class="d-flex justify-space-between w-100 pr-4">
              <v-radio label="Low" value="Low" density="compact"></v-radio>
              <v-radio label="Med" value="Med" density="compact"></v-radio>
              <v-radio label="High" value="High" density="compact"></v-radio>
            </div>
          </v-radio-group>
        </v-form>
      </v-card-text>

      <v-card-actions class="pb-6 px-6 pt-0 justify-end">
        <v-btn
          color="#1976D2"
          variant="elevated"
          class="text-white mr-2"
          style="width: 100px"
          @click="submit"
        >
          <v-icon start size="small">
            {{ isEdit ? 'mdi-pencil' : 'mdi-plus-circle' }}
          </v-icon>
          {{ isEdit ? 'UPDATE' : 'ADD' }}
        </v-btn>

        <v-btn
          color="#F44336"
          variant="elevated"
          class="text-white"
          style="width: 100px"
          @click="close"
        >
          <v-icon start size="small">mdi-cancel</v-icon>
          CANCEL
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, watch } from 'vue';

const props = defineProps(['show', 'editData', 'existingTitles']);
const emit = defineEmits(['close', 'save']);

const internalShow = ref(false);
const isEdit = ref(false);
const datePickerMenu = ref(false);
const selectedDate = ref(null);
const form = ref(null);

const task = ref({
  title: '',
  description: '',
  deadline: '',
  priority: '',
  isComplete: false,
});

// USE#112, #116, #120: Validation Rules
const rules = {
  required: (v) => !!v || 'This field is required',
  unique: (v) => !props.existingTitles.includes(v) || 'Title must be unique',
};

// Sync internal dialog state with parent
watch(
  () => props.show,
  (val) => {
    internalShow.value = val;
    if (val) {
      if (props.editData) {
        isEdit.value = true;
        task.value = { ...props.editData };
      } else {
        isEdit.value = false;
        resetForm();
      }
    }
  }
);

const formatDate = (date) => {
  if (!date) return;
  task.value.deadline = new Date(date).toLocaleDateString('en-US');
  datePickerMenu.value = false;
};

const resetForm = () => {
  task.value = {
    title: '',
    description: '',
    deadline: '',
    priority: 'Low',
    isComplete: false,
  };
  if (form.value) form.value.resetValidation();
};

const close = () => emit('close');

const submit = async () => {
  const { valid } = await form.value.validate();
  if (valid) {
    emit('save', { ...task.value });
    close();
  }
};
</script>
