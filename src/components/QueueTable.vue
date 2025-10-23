<template>
  <table id="queue-table" style="margin-left:auto;margin-right:auto">
    <tr v-for="run in queue" :key="run.id">
      <td style="text-align:center">{{ fullCategory(run) }}</td>
      <td></td>
      <td style="text-align:center" v-html="players(run)"></td>
      <td></td>
      <td style="text-align:center">{{ primaryTime(run) }}</td>
      <td></td>
      <td style="text-align:center">{{ run.date }}</td>
      <td></td>
      <td style="text-align:center">
        <a :href="run.weblink.replace('http://', 'https://')" target="_blank" class="external">Open</a>
      </td>
      <td></td>
      <td style="text-align:center" v-html="getFlag(run)"></td>
    </tr>
  </table>
</template>

<script>
// Вынесем fMap за пределы компонента
const fMap = {
  "o1y9j9v6": ["celesteFlag", "time is not a multiple of 0.017"],
  "j1npme6p": ["mcMcceFlag", "version is invalid in some way"],
  "nd2e9erd": ["mcMcceFlag", "version is invalid in some way"],
  "y65797de": ["subsurfFlag", "duplicate (D), no video (N), Tiktok video (T)"]
};

export default {
  name: 'QueueTable',
  props: {
    queue: {
      type: Array,
      default: () => []
    },
    mode: {
      type: String,
      default: 'light'
    },
    gameID: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      subsurfDupMap: {}
    }
  },
  methods: {
    fullCategory(run) {
      if (!run.category || !run.category.data) return 'Unknown Category';
      
      let subcatvals = [];
      if (run.values) {
        for (let value of Object.values(run.values)) {
          if (this.$parent.subcatMap && value in this.$parent.subcatMap) {
            subcatvals.push(this.$parent.subcatMap[value]);
          }
        }
      }
      
      let main;
      if (!run.level || run.level.data.length === 0) {
        main = run.category.data.name;
      } else {
        main = run.level.data.name;
        subcatvals.unshift(run.category.data.name);
      }
      
      return (subcatvals.length > 0) ? `${main} - ${subcatvals.join(", ")}` : main;
    },

    players(run) {
      if (!run.players || !run.players.data) return 'Unknown Player';
      return run.players.data.map(player => this.getDisplayName(player)).join("<br>");
    },

    primaryTime(run) {
      return this.strTime(run.times?.primary_t || 0);
    },

    strTime(time) {
      let milli = Math.round(time * 1000);
      let hours = (Math.floor(milli / 3600000)).toString();
      let minutes = (Math.floor((milli % 3600000) / 60000)).toString();
      let seconds = (Math.floor((milli % 60000) / 1000)).toString();
      let milliseconds = (milli % 1000).toString();
      
      if (hours !== "0") {
        if (milliseconds !== "0")
          return `${hours}:${minutes.padStart(2, "0")}:${seconds.padStart(2, "0")}.${milliseconds.padStart(3, "0")}`;
        else
          return `${hours}:${minutes.padStart(2, "0")}:${seconds.padStart(2, "0")}`;
      } else if (minutes !== "0") {
        if (milliseconds !== "0")
          return `${minutes}:${seconds.padStart(2, "0")}.${milliseconds.padStart(3, "0")}`;
        else
          return `${minutes}:${seconds.padStart(2, "0")}`;
      } else if (seconds !== "0") {
        if (milliseconds !== "0")
          return `${seconds}.${milliseconds.padStart(3, "0")}`;
        else
          return `0:${seconds.padStart(2, "0")}`;
      } else {
        return `0.${milliseconds.padStart(3, "0")}`;
      }
    },

    getDisplayName(user) {
      if (!user) return 'Unknown';
      
      if (user.rel === "user") {
        return user.names?.international || 'Unknown';
      } else if (user.rel === "guest") {
        return user.name || 'Guest';
      }
      return 'Unknown';
    },

    getFlag(run) {
      if (this.gameID in fMap) {
        const flagMethod = fMap[this.gameID][0];
        if (this[flagMethod]) {
          return this[flagMethod](run);
        }
      }
      return this.defaultFlag();
    },

    defaultFlag() {
      return "";
    },

    celesteFlag(run) {
      if (!run.times) return "";
      let milli = Math.round(run.times.primary_t * 1000);
      return (milli % 17 !== 0) 
        ? `<div title="Time is not a multiple of 0.017"><mark class="${this.mode}">F</mark></div>` 
        : "";
    },

    mcMcceFlag(run) {
      // Базовая реализация - можно расширить позже
      if (!run.values || !run.game) return "";
      return "";
    },

    subsurfFlag(run) {
      // Базовая реализация - можно расширить позже
      if (!run.players || !run.videos) return "";
      return "";
    }
  }
}
</script>




<!-- <template>
  <div class="hello">
    <h1>{{ msg }}</h1>
    <p>
      For a guide and recipes on how to configure / customize this project,<br>
      check out the
      <a href="https://cli.vuejs.org" target="_blank" rel="noopener">vue-cli documentation</a>.
    </p>
    <h3>Installed CLI Plugins</h3>
    <ul>
      <li><a href="https://github.com/vuejs/vue-cli/tree/dev/packages/%40vue/cli-plugin-babel" target="_blank" rel="noopener">babel</a></li>
      <li><a href="https://github.com/vuejs/vue-cli/tree/dev/packages/%40vue/cli-plugin-eslint" target="_blank" rel="noopener">eslint</a></li>
    </ul>
    <h3>Essential Links</h3>
    <ul>
      <li><a href="https://vuejs.org" target="_blank" rel="noopener">Core Docs</a></li>
      <li><a href="https://forum.vuejs.org" target="_blank" rel="noopener">Forum</a></li>
      <li><a href="https://chat.vuejs.org" target="_blank" rel="noopener">Community Chat</a></li>
      <li><a href="https://twitter.com/vuejs" target="_blank" rel="noopener">Twitter</a></li>
      <li><a href="https://news.vuejs.org" target="_blank" rel="noopener">News</a></li>
    </ul>
    <h3>Ecosystem</h3>
    <ul>
      <li><a href="https://router.vuejs.org" target="_blank" rel="noopener">vue-router</a></li>
      <li><a href="https://vuex.vuejs.org" target="_blank" rel="noopener">vuex</a></li>
      <li><a href="https://github.com/vuejs/vue-devtools#vue-devtools" target="_blank" rel="noopener">vue-devtools</a></li>
      <li><a href="https://vue-loader.vuejs.org" target="_blank" rel="noopener">vue-loader</a></li>
      <li><a href="https://github.com/vuejs/awesome-vue" target="_blank" rel="noopener">awesome-vue</a></li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  props: {
    msg: String
  }
}
</script>

<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
</style> 

-->