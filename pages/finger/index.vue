<template>
    <div class="pa-5">
        <v-btn @click="goBack" depressed elevation="2">ย้อนกลับ</v-btn>

        <div class="hand-wrapper mt-10">
            <v-img src="/image/default-finger.png" class="hand-image"></v-img>

            <v-img v-if="activeGroup === 'dip'" src="/image/dip-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'dip'" src="/image/dip-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'pip'" src="/image/pip-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'pip'" src="/image/pip-active.png" class="overlay"></v-img>

            <v-img v-if="activeGroup === 'mcp'" src="/image/mcp-highlight.png" class="overlay"></v-img>
            <v-img v-if="activeGroup === 'mcp'" src="/image/mcp-active.png" class="overlay"></v-img>

            <template v-if="activeGroup === 'all'">
                <v-img src="/image/others-highlight.png" class="overlay"></v-img>
                <v-img src="/image/dip-highlight.png" class="overlay"></v-img>
                <v-img src="/image/pip-highlight.png" class="overlay"></v-img>
                <v-img src="/image/mcp-highlight.png" class="overlay"></v-img>
            </template>

            <div v-for="(dot, index) in dots" :key="index" class="dot" :style="{ top: dot.top, left: dot.left }"
                @mouseenter="activeGroup = dot.group" @mouseleave="activeGroup = null"></div>

            <div class="other-area" @mouseenter="activeGroup = 'all'" @mouseleave="activeGroup = null"></div>

        </div>
    </div>
</template>

<script>
export default {
    name: "FingerPage",

    data() {
        return {
            activeGroup: null,
            dots: [
                { top: "18.5%", left: "21%", group: "dip" },
                { top: "10%", left: "33%", group: "dip" },
                { top: "6.4%", left: "43.5%", group: "dip" },
                { top: "8.4%", left: "55.7%", group: "dip" },

                { top: "24.5%", left: "24%", group: "pip" },
                { top: "18.3%", left: "34%", group: "pip" },
                { top: "15.4%", left: "44.5%", group: "pip" },
                { top: "16.5%", left: "55.7%", group: "pip" },
                { top: "32.3%", left: "76.7%", group: "pip" },

                { top: "32%", left: "28.5%", group: "mcp" },
                { top: "29.5%", left: "37%", group: "mcp" },
                { top: "27.7%", left: "45.6%", group: "mcp" },
                { top: "27.8%", left: "55%", group: "mcp" },
                { top: "41.6%", left: "69%", group: "mcp" },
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
    width: 6%;
    aspect-ratio: 1 / 1;
    border-radius: 50%;
    cursor: pointer;
    /* border: 2px solid red; */
    transform: none;
}

.other-area {
    position: absolute;
    bottom: 21.2%;
    left: 14%;
    width: 69%;
    height: 52px;
    border-radius: 30px;
    /* border: 2px solid #31c500; */
    cursor: pointer;
}

@media screen and (min-width: 390px) and (max-width: 520px){
    .other-area{
        width: 69.4%;
        /* border: 2px solid #c50000; */
        height: 37px;
    }
}
@media (max-width: 389px){
    .other-area{
        width: 69.4%;
        /* border: 2px solid #c50000; */
        height: 32px;
    }
}
</style>