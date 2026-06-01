<script setup>
import GuestLayout from '@/Layouts/GuestLayout.vue'
import Label from '@/Components/InputLabel.vue'
import Input from '@/Components/TextInput.vue'
import { ref, watch } from 'vue' // 👈 これを足す

// 👈 「初期値が入ります」というデータを持った変数を作る
const formTitle = ref('初期値が入ります')

watch(formTitle, (newValue) => {
    console.log(newValue)
})
</script>

<template>
<GuestLayout>
    <Label value="件名">タイトル</Label>
    <Input 
        v-model="formTitle"
         />
</GuestLayout>
</template>