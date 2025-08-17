<script setup lang="ts">
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import AppLayout from '@/layouts/AppLayout.vue';
import { Head, Form } from '@inertiajs/vue3';
import { type BreadcrumbItem, type TaskCategory } from '@/types';
import { ToggleGroup, ToggleGroupItem } from '@/components/ui/toggle-group';
import { Calendar } from '@/components/ui/calendar';
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover';
import { cn } from '@/lib/utils';
import { DateFormatter, getLocalTimeZone } from '@internationalized/date';
import { CalendarIcon } from 'lucide-vue-next';
import { Ref, ref, toRaw } from 'vue';
import { DateValue } from 'reka-ui';
import { Card, CardContent, CardFooter } from '@/components/ui/card';

const breadcrumbs: BreadcrumbItem[] = [
    { title: 'Dashboard', href: '/dashboard' },
    { title: 'Tasks', href: '/tasks' },
    { title: 'Create', href: '/tasks/create' },
];

interface Props {
    categories: TaskCategory[];
}

const props = defineProps<Props>();

const categories = props.categories;

const df = new DateFormatter('en-US', {
    dateStyle: 'long',
});

const due_date = ref() as Ref<DateValue>;
const selectedCategories = ref<number[]>([]);
</script>

<template>
    <AppLayout :breadcrumbs="breadcrumbs">
        <Head title="Create Task" />
        <div class="flex h-full flex-1 flex-col gap-4 rounded-xl p-4">
            <Form
                method="post"
                :action="route('tasks.store')"
                :transform="
                    (data) => ({
                        ...data,
                        due_date: due_date ? toRaw(due_date).toString() : null,
                        categories: selectedCategories,
                    })
                "
                v-slot="{ errors, processing, progress }"
                class="space-y-6"
            >
                <Card class="py-6">
                    <CardContent class="grid grid-cols-3 gap-4 space-y-6">
                        <div class="grid gap-2">
                            <Label htmlFor="name">Task Name *</Label>

                            <Input id="name" name="name" class="mt-1 block w-full" />

                            <InputError :message="errors.name" />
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
                        </div>

                        <div class="grid gap-2">
                            <Label htmlFor="selectedCategories">Categories</Label>

                            <ToggleGroup type="multiple" variant="outline" size="lg" v-model="selectedCategories">
                                <ToggleGroupItem v-for="category in categories" :key="category.id" :value="category.id">
                                    {{ category.name }}
                                </ToggleGroupItem>
                            </ToggleGroup>

                            <InputError :message="errors.categories" />
                        </div>
                    </CardContent>
                    <CardFooter>
                        <div class="flex items-center gap-4">
                            <Button :disabled="processing" variant="default">Create Task</Button>
                        </div>
                    </CardFooter>
                </Card>
            </Form>
        </div>
    </AppLayout>
</template>
