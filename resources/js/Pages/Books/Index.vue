<script setup>
import { Link, router } from '@inertiajs/vue3'
import { ref } from 'vue'

const props = defineProps({
    books: {
        type: Array,
        default: () => []
    },
    flash: {
        type: Object,
        default: () => ({
            success: null,
            error: null
        })
    },
    search: {
        type: String,
        default: ''
    }
})

const search = ref(props.search)

function submitSearch() {
    router.get(
        route('books.index'),
        { search: search.value },
        {
            preserveState: true,
            preserveScroll: true
        }
    )
}
</script>

<template>
    <div class="p-6">

        <!-- Flash Success -->
        <div
            v-if="flash.success"
            class="mb-4 rounded bg-green-100 px-4 py-3 text-green-700"
        >
            {{ flash.success }}
        </div>

        <!-- Flash Error -->
        <div
            v-if="flash.error"
            class="mb-4 rounded bg-red-100 px-4 py-3 text-red-700"
        >
            {{ flash.error }}
        </div>

        <!-- Header -->
        <div class="flex justify-between items-center mb-6">
            <h1 class="text-2xl font-bold">
                Data Buku
            </h1>

            <Link
                :href="route('books.create')"
                class="bg-blue-500 text-white px-4 py-2 rounded"
            >
                Tambah Buku
            </Link>
        </div>

        <!-- Pencarian -->
        <form
            @submit.prevent="submitSearch"
            class="mb-6 flex gap-2"
        >
            <input
                v-model="search"
                type="text"
                placeholder="Cari kode buku, judul, atau pengarang..."
                class="border border-gray-300 rounded px-4 py-2 w-full"
            />

            <button
                type="submit"
                class="bg-blue-500 text-white px-4 py-2 rounded"
            >
                Cari
            </button>
        </form>

        <!-- Tabel Buku -->
        <div class="overflow-x-auto">
            <table class="w-full border-collapse border border-gray-300">
                <thead>
                    <tr class="bg-gray-100">
                        <th class="border border-gray-300 px-4 py-2">
                            No
                        </th>

                        <th class="border border-gray-300 px-4 py-2">
                            Kode Buku
                        </th>

                        <th class="border border-gray-300 px-4 py-2">
                            Judul
                        </th>

                        <th class="border border-gray-300 px-4 py-2">
                            Pengarang
                        </th>

                        <th class="border border-gray-300 px-4 py-2">
                            Tahun
                        </th>

                        <th class="border border-gray-300 px-4 py-2">
                            Stok
                        </th>
                    </tr>
                </thead>

                <tbody>
                    <tr
                        v-for="(book, index) in books"
                        :key="book.id"
                    >
                        <td class="border border-gray-300 px-4 py-2">
                            {{ index + 1 }}
                        </td>

                        <td class="border border-gray-300 px-4 py-2">
                            {{ book.kode_buku }}
                        </td>

                        <td class="border border-gray-300 px-4 py-2">
                            {{ book.judul }}
                        </td>

                        <td class="border border-gray-300 px-4 py-2">
                            {{ book.pengarang }}
                        </td>

                        <td class="border border-gray-300 px-4 py-2">
                            {{ book.tahun }}
                        </td>

                        <td class="border border-gray-300 px-4 py-2">
                            {{ book.stok }}
                        </td>
                    </tr>

                    <tr v-if="books.length === 0">
                        <td
                            colspan="6"
                            class="border border-gray-300 px-4 py-4 text-center"
                        >
                            Belum ada data buku.
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

    </div>
</template>
