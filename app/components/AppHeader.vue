<script setup lang="ts">
import logo from '~/assets/img/logo.jpg'
import profile from '~/assets/img/profile.png'
import SettingIcon from './icon/SettingIcon.vue';

const menus = computed(() =>[
    {
        label: 'Men',
        to: '#',
    },
    {
        label: 'Women',
        to: '#',
    },
    {
        label: 'T-Shirts',
        to: '#',
    },
    {
        label: 'Accessories',
        to: '#',
    },
    {
        label: 'Shoes',
        to: '#',
    }
])
</script>
<template>
    <div class="w-full grid grid-cols-12 text-white py-3 shadow-xl border border-b-slate-400">
        <div class="col-span-3 text-2xl pr-2 flex justify-end">
            <img :src="logo" alt="" class="h-20 w-20 rounded-full">
        </div>
        <div class="col-span-6  text-black flex items-center justify-center">
            <ul class="flex flex-nowrap gap-6 whitespace-nowrap text-2xl">
                <li v-for="menu in menus">
                    <NuxtLink :to="menu.to">
                        {{ menu.label }}
                    </NuxtLink> 
                </li>
            </ul>
        </div>
        <div class="col-span-3 flex justify-center items-center gap-2">
            <!-- <div> -->
                <SettingIcon class="text-black" />
                <img :src="profile" alt="" class="h-10 w-10 rounded-full">
            <!-- </div> -->
        </div>
    </div>
</template>