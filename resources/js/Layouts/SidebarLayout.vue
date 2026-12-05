<script setup>
import { Link, usePage } from '@inertiajs/vue3';

const page = usePage();

const menu = [
    { label: 'Dashboard', href: '/dashboard' },
    { label: 'Beranda', href: '/' },
    { label: 'Data Buku', href: '/books' },
    { label: 'Data Anggota', href: '/members' },
    { label: 'Peminjaman', href: '/loans' },
];

function aktif(href) {
    if (href === '/') return page.url === '/';
    return page.url.startsWith(href);
}
</script>

<template>
    <div class="flex min-h-screen">
        <!-- Sidebar -->
        <aside class="w-56 shrink-0 bg-slate-900 p-5 text-white">
            <h2 class="mb-6 text-lg font-bold">Perpustakaan Mini</h2>

            <nav class="flex flex-col gap-1">
                <Link
                    v-for="item in menu"
                    :key="item.href"
                    :href="item.href"
                    class="rounded px-3 py-2 hover:bg-slate-700"
                    :class="{ 'bg-slate-700 font-semibold': aktif(item.href) }"
                >
                    {{ item.label }}
                </Link>
            </nav>

            <div class="mt-8 border-t border-slate-700 pt-4 text-sm">
                <p class="mb-2 text-slate-300">{{ page.props.auth.user.name }}</p>
                <Link :href="route('logout')" method="post" as="button" class="text-red-300 hover:text-red-200">
                    Keluar
                </Link>
            </div>
        </aside>

        <!-- Konten halaman -->
        <main class="flex-1 bg-white">
            <slot />
        </main>
    </div>
</template>