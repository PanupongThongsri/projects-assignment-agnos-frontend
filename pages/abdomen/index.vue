<template>
    <div class="pa-5">
        <v-btn @click="goBack" depressed elevation="2">ย้อนกลับ</v-btn>

        <div class="hand-wrapper mt-10">
            <v-img src="/image/default-abs.png" class="hand-image"></v-img>

            <v-img v-if="activeGroup === 'ruq'" src="/image/ruq-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'ruq'" src="/image/ruq-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'epigastrium'" src="/image/epigastrium-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'epigastrium'" src="/image/epigastrium-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'luq'" src="/image/luq-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'luq'" src="/image/luq-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'umbilicus'" src="/image/umbilicus-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'umbilicus'" src="/image/umbilicus-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'rlq'" src="/image/rlq-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'rlq'" src="/image/rlq-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'suprapubic'" src="/image/suprapubic-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'suprapubic'" src="/image/suprapubic-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'llq'" src="/image/llq-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'llq'" src="/image/llq-active.png" class="overlay"></v-img>

            <template v-if="activeGroup === 'all'">
                <v-img src="/image/all-over-highlight.png" class="overlay"></v-img>

                <v-img src="/image/ruq-highlight.png" class="overlay"></v-img>
                <v-img src="/image/epigastrium-highlight.png" class="overlay"></v-img>
                <v-img src="/image/luq-highlight.png" class="overlay"></v-img>

                <v-img src="/image/umbilicus-highlight.png" class="overlay"></v-img>

                <v-img src="/image/rlq-highlight.png" class="overlay"></v-img>
                <v-img src="/image/suprapubic-highlight.png" class="overlay"></v-img>
                <v-img src="/image/llq-highlight.png" class="overlay"></v-img>
            </template>

            <div v-for="(dot, index) in dots" :key="index" class="dot" :style="{ top: dot.top, left: dot.left }"
                @mouseenter="activeGroup = dot.group" @mouseleave="activeGroup = null"></div>

            <div class="other-area" @mouseenter="activeGroup = 'all'" @mouseleave="activeGroup = null"></div>

        </div>
    </div>
</template>

<script>
export default {
    name: "AbdomenPage",

    data() {
        return {
            activeGroup: null,
            dots: [
                { top: "34.7%", left: "34%", group: "ruq" },
                { top: "29%", left: "44%", group: "epigastrium" },
                { top: "34.7%", left: "53.9%", group: "luq" },

                { top: "39%", left: "43.9%", group: "umbilicus" },

                { top: "43.8%", left: "33.2%", group: "rlq" },
                { top: "47.9%", left: "43.9%", group: "suprapubic" },
                { top: "43.8%", left: "54.5%", group: "llq" },
            ]
        };
    },

    methods: {
        goBack() {
            this.$router.push("/");
        }
    }
};

</script>

<style>
.hand-wrapper {
    position: relative;
    width: 530px;
    max-width: 100%;
    margin: 0 auto;
    aspect-ratio: 460 / 680;
}

.hand-image {
    width: 100%;
    pointer-events: none;
}

.overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
}

.dot {
    position: absolute;
    width: 9.6%;
    aspect-ratio: 1 / 1;
    border-radius: 20%;
    cursor: pointer;
    /* border: 2px solid blue; */
    transform: none;
}

.other-area {
    position: absolute;
    bottom: 23.2%;
    left: 31.3%;
    width: 33.5%;
    height: 58px;
    border-radius: 30px;
    /* border: 2px solid #31c500; */
    cursor: pointer;
}

@media screen and (min-width: 390px) and (max-width: 520px){
    .other-area{
        width: 33.5%;
        /* border: 2px solid #c50000; */
        height: 37px;
    }
}
@media (max-width: 389px){
    .other-area{
        width: 33.5%;
        /* border: 2px solid #c50000; */
        height: 32px;
    }
}
</style>