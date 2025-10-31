<template>
  <div id="IdClock">
    <h1 class="date">{{ date }}</h1>
    <h1 class="time">{{ time }}</h1>
  </div>
</template>

<script>
export default {
  name: "IdClock",
  data() {
    return {
      date: new Date().toLocaleDateString(),
      time: new Date().toLocaleTimeString(),
    };
  },

  mounted() {
    setInterval(() => {
      this.date = new Date().toLocaleDateString();
      this.time = new Date().toLocaleTimeString();
    }, 1000);
  },
};
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Bitcount+Grid+Single:wght@100..900&display=swap");
#IdClock {
  font-family: "Bitcount Grid Single", system-ui;
  font-weight: bold;
}
</style>
