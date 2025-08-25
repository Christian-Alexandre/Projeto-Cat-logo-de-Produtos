<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm } from '@inertiajs/vue3';
import InputError from '@/components/InputError.vue';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Button } from '@/components/ui/button';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Post Edit',
        href: '/posts/create',
    },
];

const props = defineProps({
    post : Object
})
const form = useForm({
    title: props.post.title,
    body: props.post.body,
})

function submit() {
    form.put(route('posts.update', props.post.id), {
        preserveScroll: true,
        onSuccess () {
        form.reset()
    },
    })
}

</script>

<template>
    <Head title="Editor de Produtos" />

    <AppLayout :breadcrumbs="breadcrumbs">

        <div class="mb-4 mt-4 ml-4">
            <Link href="/posts" class="cursor-pointer mb-6 px-3 py-2 text-xs font-medium text-white bg-blue-700 rounded-lg hover:bg-blue-800 focus:ring-4 focus:outline-none focus:ring-blue-300 dark:bg-blue-600 dark:hover:bg-blue-700 dark:focus:ring-blue-800">
                        Voltar para Lista de Produtos
            </Link>
        </div>

        <form @submit.prevent="submit">
            <div class="grid gap-2 mb-4 mt-4 ml-4">
                <Label for="title">Title</Label>
                <Input
                    id="title"
                    type="text"
                    class="mt-1 block w-full"
                    v-model="form.title"
                    placeholder="Title"
                />
                <InputError class="mt-2" :message="form.errors.title" />
            </div>
            <div class="grid gap-2 mt-4 mb-4 ml-4">
                <Label for="body">Body</Label>
                <textarea
                    id="body"
                    type="text"
                    class="mt-1 block w-full flex h-15 w-full min-w-0 rounded-md border bg-transparent px-3 py-1 text-base shadow-xs transition-[color,box-shadow] outline-none file:inline-flex file:h-7 file:border-0 file:bg-transparent file:text-sm file:font-medium disabled:pointer-events-none disabled:cursor-not-allowed disabled:opacity-50 md:text-sm','focus-visible:border-ring focus-visible:ring-ring/50 focus-visible:ring-[3px]','aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive"
                    v-model="form.body"
                    placeholder="Title"
                ></textarea>
                <InputError class="mt-2" :message="form.errors.body" />
            </div>

            <div class="flex items-center gap-4 mt-4 mb-4 ml-4">
                <Button>Atualizar</Button>
            </div> 
        </form>




    </AppLayout>
</template>
