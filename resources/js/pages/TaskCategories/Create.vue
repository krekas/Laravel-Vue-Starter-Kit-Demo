<script setup lang="ts">
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import AppLayout from '@/layouts/AppLayout.vue';
import { BreadcrumbItem } from '@/types';
import { Head, Form } from '@inertiajs/vue3';

const breadcrumbs: BreadcrumbItem[] = [
    { title: 'Dashboard', href: '/dashboard' },
    { title: 'Tasks', href: '/tasks' },
    {
        title: 'Task Categories',
        href: '/task-categories',
    },
    { title: 'Create', href: '/task-categories/create' },
];
</script>

<template>
    <AppLayout :breadcrumbs="breadcrumbs">
        <Head title="Create Task" />
        <div class="flex h-full flex-1 flex-col gap-4 rounded-xl p-4">
            <Form
                method="post"
                :action="route('task-categories.store')"
                class="space-y-6"
                v-slot="{ errors, processing }"
            >
                <div class="grid gap-2">
                    <Label htmlFor="name">Name *</Label>

                    <Input id="name" name="name" class="mt-1 block w-full" />

                    <InputError :message="errors.name" />
                </div>
                <div class="flex items-center gap-4">
                    <Button :disabled="processing" variant="default">Create Category</Button>
                </div>
            </Form>
        </div>
    </AppLayout>
</template>
