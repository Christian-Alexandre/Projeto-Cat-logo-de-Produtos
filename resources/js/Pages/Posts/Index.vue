<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm } from '@inertiajs/vue3';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Produtos',
        href: '/posts',
    },
];

const props = defineProps({
    posts: Array
})

const form = useForm()

function deleteItem(id){
    if (confirm("Você tem certeza que deseja deletar este item?")) {
        form.delete(route('posts.destroy', id), {
            preserveScroll: true
        })
}
}

</script>
<template>
    <Head title="Produtos" />

    <AppLayout :breadcrumbs="breadcrumbs">

        <div class="mb-4 mt-4 ml-4">
            <Link href="/posts/create" class="cursor-pointer px-3 py-2 text-xs font-medium text-white bg-green-700 rounded-lg hover:bg-green-800 focus:ring-4 focus:outline-none focus:ring-blue-300 dark:bg-green-600 dark:hover:bg-green-700 dark:focus:ring-green-800">
                        Criar Novo Produto
            </Link>
        </div>

        <div class="mb-4 mt-2 ml-4 flex items-center gap-2">
    <input 
        type="text" 
        v-model="form.search" 
        placeholder="Pesquisar Produtos..." 
        class="mt-1 block w-full flex h-10 w-full min-w-0 rounded-md border bg-transparent px-3 py-1 text-base shadow-xs transition-[color,box-shadow] outline-none file:inline-flex file:h-7 file:border-0 file:bg-transparent file:text-sm file:font-medium disabled:pointer-events-none disabled:cursor-not-allowed disabled:opacity-50 md:text-sm','focus-visible:border-ring focus-visible:ring-ring/50 focus-visible:ring-[3px]','aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive"
    />
    <button 
        @click.prevent="submitSearch" 
        class="cursor-pointer px-3 py-2 text-xs font-medium text-white bg-blue-700 rounded-lg hover:bg-blue-800 focus:ring-4 focus:outline-none focus:ring-blue-300 dark:bg-blue-600 dark:hover:bg-blue-700 dark:focus:ring-blue-800"
    >
        Buscar
    </button>
</div>

        <div class="overflow-x-auto p-3">
            <table class="w-full text-sm text-left rtl:text-right text-gray-500 dark:text-gray-400">
            <thead class="text-xs text-gray-700 uppercase bg-gray-50 dark:bg-gray-700 dark:text-gray-400">
                <tr>
                    <th scope="col" class="px-6 py-3">ID</th>
                    <th scope="col" class="px-6 py-3">Titulo</th>
                    <th scope="col" class="px-6 py-3">Descrição</th>
                    <th scope="col" class="px-6 py-3">Marca</th>
                    <th scope="col" class="px-6 py-3">Preço</th>
                    <th scope="col" class="px-6 w-70 py-3" style="width: 250px;">Ações</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="post in posts" class="odd:bg-white odd:dark:bg-gray-900 even:bg-gray-50 even:dark:bg-gray-800 border-b dark:border-gray-700 border-gray-200">
                    <td class="px-6 py-2 font-medium text-gray-900 dark:text-white">{{ post.id }}</td>
                    <td class="px-6 py-2 text-gray-600 dark:text-gray-300">{{ post.title }}</td>
                    <td class="px-6 py-2 text-gray-600 dark:text-gray-300">{{ post.body }}</td>
                    <td class="px-6 py-2 text-gray-600 dark:text-gray-300">{{ post.mark }}</td>
                    <td class="px-6 py-2 text-gray-600 dark:text-gray-300">{{ post.price }}</td>
                    <td class="px-6 py-2">
                        <Link :href="`/posts/${post.id}/edit`" class="cursor-pointer px-3 py-2 text-xs font-medium text-white bg-blue-700 rounded-lg hover:bg-blue-800 focus:ring-4 focus:outline-none focus:ring-blue-300 dark:bg-blue-600 dark:hover:bg-blue-700 dark:focus:ring-blue-800">
                            Editar
                        </Link>

                    <button @click="deleteItem(post.id)" class="cursor-pointer px-3 py-2 text-xs font-medium text-white bg-red-700 rounded-lg hover:bg-red-800 focus:ring-4 focus:outline-none focus:ring-red-300 dark:bg-red-600 dark:hover:bg-red-700 dark:focus:ring-red-800 ml-1">
                        Deletar
                    </button>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>


    </AppLayout>
</template>

