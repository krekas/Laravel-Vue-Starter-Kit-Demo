<script setup lang="ts">
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Switch } from '@/components/ui/switch';
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem, type Task, type TaskCategory } from '@/types';
import { ToggleGroup, ToggleGroupItem } from '@/components/ui/toggle-group';
import { Head, Form } from '@inertiajs/vue3';
import { Calendar } from '@/components/ui/calendar';
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover';
import { cn } from '@/lib/utils';
import { DateFormatter, getLocalTimeZone, parseDate } from '@internationalized/date';
import { CalendarIcon } from 'lucide-vue-next';
import { Ref, ref, toRaw } from 'vue';
import { DateValue } from 'reka-ui';

const breadcrumbs: BreadcrumbItem[] = [
    { title: 'Dashboard', href: '/dashboard' },
    { title: 'Tasks', href: '/tasks' },
    { title: 'Edit', href: '' },
];

interface Props {
    task: Task;
    categories: TaskCategory[];
}

const props = defineProps<Props>();

const task = props.task;
const categories = props.categories;

const df = new DateFormatter('en-US', {
    dateStyle: 'long',
});

const due_date = ref(task.due_date ? parseDate(task.due_date.substring(0, 10)) : undefined) as Ref<DateValue>;
const selectedCategories = ref<number[]>(task.task_categories.map((category) => category.id));
</script>

<template>
    <AppLayout :breadcrumbs="breadcrumbs">
        <Head title="Edit Task" />
        <div class="flex h-full flex-1 flex-col gap-4 rounded-xl p-4">
            <Form
                method="post"
                :action="route('tasks.update', task.id)"
                :transform="(data) => ({
                    ...data,
                    due_date: due_date ? toRaw(due_date).toString() : null,
                    categories: selectedCategories,
                    _method: 'PUT',
                })"
                v-slot="{ errors, processing, progress }"
                class="space-y-6"
            >
                <div class="grid gap-2">
                    <Label htmlFor="name">Task Name *</Label>

                    <Input id="name" name="name" :default-value="task.name" class="mt-1 block w-full" />

                    <InputError :message="errors.name" />
                </div>

                <div class="grid gap-2">
                    <Label htmlFor="is_completed">Completed?</Label>

                    <Switch id="is_completed" name="is_completed" :default-value="task.is_completed" class="mt-1" />

                    <InputError :message="errors.is_completed" />
                </div>

                <div class="grid gap-2">
                    <Label htmlFor="name">Due Date</Label>

                    <Popover>
                        <PopoverTrigger as-child>
                            <Button
                                variant="outline"
                                :class="cn('w-[280px] justify-start text-left font-normal', !due_date && 'text-muted-foreground')"
                            >
                                <CalendarIcon class="mr-2 h-4 w-4" />
                                {{ due_date ? df.format(due_date.toDate(getLocalTimeZone())) : 'Pick a date' }}
                            </Button>
                        </PopoverTrigger>
                        <PopoverContent class="w-auto p-0">
                            <Calendar v-model="due_date" initial-focus />
                        </PopoverContent>
                    </Popover>

                    <InputError :message="errors.due_date" />
                </div>

                <div class="grid gap-2">
                    <Label htmlFor="name">Media</Label>

                    <Input type="file" id="media" name="media" class="mt-1 block w-full" />

                    <progress v-if="progress" :value="progress.percentage" max="100">{progress.percentage}%</progress>

                    <InputError :message="errors.media" />

                    <img v-if="task.mediaFile" :src="task.mediaFile.original_url" :alt="task.name" class="w-32 h-32 rounded-lg mx-auto mt-2" />
                </div>

                <div class="grid gap-2">
                    <Label htmlFor="selectedCategories">Categories</Label>

                    <ToggleGroup
                        type="multiple"
                        variant="outline"
                        size="lg"
                        v-model="selectedCategories"
                        :default-value="selectedCategories.toString()"
                    >
                        <ToggleGroupItem
                            v-for="category in categories"
                            :key="category.id"
                            :value="category.id"
                        >
                            {{ category.name }}
                        </ToggleGroupItem>
                    </ToggleGroup>

                    <InputError :message="errors.categories" />
                </div>

                <div class="flex items-center gap-4">
                    <Button :disabled="processing" variant="default">Update Task</Button>
                </div>
            </Form>
        </div>
    </AppLayout>
</template>
