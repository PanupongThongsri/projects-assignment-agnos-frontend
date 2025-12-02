<template>
  <v-container 
    class="d-flex flex-column justify-center align-center pa-0" 
    style="height: 100vh;"
  >
    <div class="title-text mb-6">
      โปรดเลือกตำแหน่งความเจ็บปวด
    </div>
    <div class="box-card">
      <div class="btn-finger" @click="toFinger">บริเวณนิ้ว</div>
      <div class="btn-abdomen" @click="toAbdomen">บริเวณหน้าท้อง</div>
    </div>
  </v-container>
</template>


<script>
export default {
  name: 'IndexPage',

  methods: {
    toFinger(){
      this.$router.push('/finger')
    },

    toAbdomen(){
      this.$router.push('/abdomen')
    },
  }
}
</script>
