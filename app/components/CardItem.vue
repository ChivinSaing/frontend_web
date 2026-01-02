<template>
    <div class=" bg-white rounded-lg shadow p-4">
        <!-- Image -->
        <div class="h-40 bg-gray-100 rounded flex items-center justify-center mb-3">
            <span class="text-gray-400 text-sm">
                <img src="https://t3.ftcdn.net/jpg/06/85/72/72/360_F_685727285_1c35GcwSZpIRuPrYKxqlHNQwiO5dlRlu.jpg" alt="">
            </span>
        </div>

        <!-- Category -->
        <p class="text-xs text-gray-400 uppercase mb-1">
            Category
        </p>

        <!-- Title -->
        <h3 class="text-sm font-semibold text-gray-800 mb-1 line-clamp-2">
            Product Title
        </h3>

        <!-- Description -->
        <p class="text-xs text-gray-500 mb-2 line-clamp-3">
            Short product description goes here. Simple and clean design.
        </p>

        <!-- Rating -->
        <div class="flex items-center gap-1 text-xs mb-2">
            <span class="text-yellow-500">★ ★ ★ ★ ☆</span>
            <span class="text-gray-400">(120)</span>
        </div>

        <!-- Price + Button -->
        <div class="flex items-center justify-between mt-2">
            <span class="text-green-600 font-bold">
                $99.99
            </span>

            <button class="px-3 py-1 text-xs bg-black text-white rounded hover:bg-gray-800">
                Add
            </button>
        </div>
    </div>
</template>
