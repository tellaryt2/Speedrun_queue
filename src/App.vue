<template>
  <div id="app" :class="mode">
    <h1 style="text-align:center">QueueClient</h1>
    
    <div id="header" style="text-align:center">
      <span v-if="mode === 'light'">
        <button class="link" @click="toggleMode">Dark Mode</button>
      </span>
      <span v-else>
        <button class="link" @click="toggleMode">Light Mode</button>
      </span> 
      &bull;
      <a href="https://github.com/randomidiot13/queueclient-web" target="_blank" class="external">GitHub</a>
    </div>

    <div id="prompt" style="text-align:center">
      <p>Enter the abbreviation for the game you wish to fetch the queue of:</p>
      <form @submit.prevent="userGetQueue">
        <input 
          type="text" 
          v-model="abbreviation" 
          :class="mode" 
          size="30"
        />
        <input 
          type="submit" 
          :class="mode" 
          value="Fetch Queue"
        />
      </form>
    </div>

    <div id="pre-table" style="text-align:center">
      <p id="category-error">
        <select 
          v-if="allCategories.length > 0" 
          v-model="selectedCategory" 
          :class="mode"
          @change="editWorkingQueue"
        >
          <option v-for="cat in allCategories" :key="cat" :value="cat">
            {{ cat }}
          </option>
        </select>
        <button v-if="allCategories.length > 0" @click="editWorkingQueue" :class="mode">
          Apply
        </button>
      </p>
      <p style="white-space:pre" id="game-title">{{ gameTitle }}</p>
    </div>

    <QueueTable 
      :queue="workingQueue"
      :mode="mode"
      :gameID="gameID"
      @update-flag="updateFlag"
    />
  </div>
</template>

<script>
import QueueTable from './components/QueueTable.vue'

const HEADER = "https://www.speedrun.com/api/v1/";

export default {
  name: 'App',
  components: {
    QueueTable
  },
  data() {
    return {
      mode: 'light',
      abbreviation: '',
      gameID: '',
      gameName: '',
      queue: [],
      workingQueue: [],
      allCategories: [],
      selectedCategory: 'All Categories',
      gameTitle: '',
      varMap: {},
      subcatMap: {},
      subsurfDupMap: {}
    }
  },
  methods: {
    toggleMode() {
      this.mode = this.mode === 'light' ? 'dark' : 'light';
    },

    async jsonFromUrlAwait(url) {
      let resp = await fetch(url);
      if (resp.ok)
        return resp.json();
      else
        throw resp.status;
    },

    async jsonFromSrcAwait(shortUrl) {
      return await this.jsonFromUrlAwait(HEADER + shortUrl);
    },

    async continualDataAwaitFastReverse(shortUrl, limit) {
      if (limit % 200)
        throw "Limit must be a multiple of 200";
      if (limit > 10000)
        throw "Limit must be no greater than 10000";
      
      let hold = [];
      let holdD = {};
      let ascHi;
      let descLo;

      const nextAwaitFastReverse = async (start, reverse) => {
        let promises = [];
        let dir = reverse ? "desc" : "asc";
        for (let i = 0; i < limit; i += 200) {
          promises.push(this.jsonFromSrcAwait(
            shortUrl + (shortUrl.includes("?") ? "&" : "?") + `orderby=submitted&direction=${dir}&max=200` +
            `&offset=${start * limit + i}`
          ).then(json => {
            hold.push(...json.data.map(this.freeRun));
            if (i === limit - 200 && json.data.length > 0) {
              if (reverse) {
                descLo = json.data[json.data.length - 1].submitted;
              } else {
                ascHi = json.data[json.data.length - 1].submitted;
              }
            }
          }));
        }
        await Promise.all(promises);
        if ((ascHi === undefined || descLo === undefined || ascHi <= descLo) && hold.length === (start + 1) * limit + 10000 * reverse) {
          if (hold.length === 10000 && !reverse)
            await nextAwaitFastReverse(0, true);
          else if (hold.length === 20000)
            throw -1;
          else
            await nextAwaitFastReverse(start + 1, reverse);
        }
      };

      await nextAwaitFastReverse(0, false);
      for (let run of hold) {
        if (!(run.id in holdD)) {
          holdD[run.id] = run;
        }
      }
      return Object.values(holdD);
    },

    freeRun(run) {
      const CAT_FREE = ["links", "miscellaneous", "players", "rules", "type", "weblink"];
      const PLAYER_FREE = ["assets", "hitbox", "links", "pronouns", "signup", "speedrunslive", "supporterAnimation", "twitch", "twitter",
                          "weblink", "youtube"];
      const RUN_FREE = ["comment", "links", "splits", "status", "system"];
      
      for (let prop of CAT_FREE)
        delete run.category.data[prop];
      if (run.level.data.length !== 0) {
        for (let prop of CAT_FREE)
          delete run.level.data[prop];
      }
      for (let player of run.players.data) {
        for (let prop of PLAYER_FREE)
          delete player[prop];
      }
      for (let prop of RUN_FREE)
        delete run[prop];
      return run;
    },

    fullCategory(run) {
      let subcatvals = [];
      for (let value of Object.values(run.values)) {
        if (value in this.subcatMap)
          subcatvals.push(this.subcatMap[value]);
      }
      let main;
      if (run.level.data.length === 0)
        main = run.category.data.name;
      else {
        main = run.level.data.name;
        subcatvals.unshift(run.category.data.name);
      }
      return ((subcatvals.length > 0) ? `${main} - ${subcatvals.join(", ")}` : main);
    },

    dispError(msg) {
      this.gameTitle = '';
      this.workingQueue = [];
      // Можно добавить уведомление об ошибке
      console.error(msg);
    },

    async getQueue() {
      let abbr = this.abbreviation;
      try {
        var gameObj = await this.jsonFromSrcAwait(`games/${abbr}`);
      }
      catch (code) {
        let errorMsg;
        if (code === 404) {
          errorMsg = `Invalid game: ${this.escape(abbr)}`;
        } else if (code >= 400) {
          errorMsg = `Speedrun.com server error (${code})`;
        } else {
          errorMsg = "Unknown error";
        }
        this.dispError(errorMsg);
        return;
      }
      
      this.gameID = gameObj.data.id;
      this.gameName = gameObj.data.names.international;
      
      try {
        this.queue = await this.continualDataAwaitFastReverse(
          `runs?game=${this.gameID}&status=new&embed=category,level,players`, 
          5000
        );
      }
      catch (code) {
        let errorMsg;
        if (code >= 400) {
          errorMsg = `Speedrun.com server error (${code})`;
        } else if (code === -1) {
          errorMsg = `Queue for ${this.gameName} has more than 20000 runs. Could not fetch the entire queue.`;
        } else {
          errorMsg = "Unknown error";
        }
        this.dispError(errorMsg);
        return;
      }
      
      this.queue.sort((a, b) => ((a.submitted !== b.submitted) ? ((a.submitted > b.submitted) - 0.5) : 0));
      this.queue.sort((a, b) => ((a.date !== b.date) ? ((a.date > b.date) - 0.5) : 0));
      
      try {
        var varObj = await this.jsonFromSrcAwait(`games/${this.gameID}/variables`);
      }
      catch (code) {
        let errorMsg;
        if (code >= 400) {
          errorMsg = `Speedrun.com server error (${code})`;
        } else {
          errorMsg = "Unknown error";
        }
        this.dispError(errorMsg);
        return;
      }
      
      this.varMap = {};
      this.subcatMap = {};
      for (let variable of varObj.data) {
        this.varMap[variable.id] = variable.name;
        for (let value in variable.values.values) {
          this.varMap[value] = variable.values.values[value].label;
          if (variable["is-subcategory"])
            this.subcatMap[value] = variable.values.values[value].label;
        }
      }
      
      let allCats = [];
      for (let run of this.queue) {
        let fullCat = this.fullCategory(run);
        if (!allCats.includes(fullCat))
          allCats.push(fullCat);
      }
      allCats.sort((a, b) => ((a > b) - 0.5));
      allCats.unshift("All Categories");
      this.allCategories = allCats;
      this.selectedCategory = "All Categories";
      this.editWorkingQueue();
    },

    editWorkingQueue() {
      let selected = this.selectedCategory;
      let title;
      if (selected === "All Categories") {
        this.workingQueue = this.queue.map((run, index) => ({ ...run, index }));
        title = `${this.gameName}\n${this.workingQueue.length} run${(this.workingQueue.length !== 1) ? "s" : ""}`;
      } else {
        this.workingQueue = [];
        let i = 0;
        for (let run of this.queue) {
          if (this.fullCategory(run) === selected)
            this.workingQueue.push({ ...run, index: i });
          i++;
        }
        title = `${this.gameName}\n${selected}\n${this.workingQueue.length} run${(this.workingQueue.length !== 1) ? "s" : ""}`;
      }
      
      if (this.workingQueue.length > 0) {
        let total = 0;
        for (let run of this.workingQueue)
          total += run.times.primary_t;
        title += `\nTotal time ${this.strTime(total)}, average ${this.strTime(total / this.workingQueue.length)}`;
      }
      
      this.gameTitle = title;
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
          return `${hours}:${minutes.padStart(2, "0")}:${seconds.padStart(2, "0")}`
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
      } else
        return `0.${milliseconds.padStart(3, "0")}`;
    },

    userGetQueue() {
      window.location.hash = this.abbreviation;
      this.getQueue();
    },

    escape(str) {
      if (str === null)
        return "null";
      else if (str === undefined)
        return "undefined";
      else
        return str.replaceAll("&", "&amp;").replaceAll("<", "&lt;").replaceAll(">", "&gt;");
    },

    updateFlag(runId, flagHtml) {
      // Этот метод будет вызываться дочерним компонентом для обновления флагов
      const runIndex = this.workingQueue.findIndex(run => run.id === runId);
      if (runIndex !== -1) {
        this.$set(this.workingQueue[runIndex], 'flag', flagHtml);
      }
    }
  },
  mounted() {
    if (window.location.hash.length > 0) {
      this.abbreviation = window.location.hash.substring(1);
      this.getQueue();
    }
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css?family=Noto+Serif&display=swap');

body.light {
  background: white;
  color: black;
}
body.dark {
  background: #222;
  color: #e6e6e6;
}
button.dark, input.dark, select.dark {
  background: #3b3b3b;
  color: #e6e6e6;
}
button.dark, input.dark {
  border-width: 1px;
}
.xlight.dark, .xdark.light {
  display: none;
}
a:link {
  color: #08e;
}
a:visited {
  color: #af69ef;
}
.external:after {
  content: url(https://upload.wikimedia.org/wikipedia/commons/4/44/Icon_External_Link.svg);
  margin: 0 0 0 3px;
}
button.link {
  background: none!important;
  border: none!important;
  padding: 0!important;
  font-family: sans-serif;
  font-size: medium;
  color: #08e!important;
  text-decoration: underline;
  cursor: pointer;
}
mark.light {
  background-color: yellow;
  color: black;
}
mark.dark {
  background-color: transparent;
  color: yellow;
}
</style>


<!-- <template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png">
    <HelloWorld msg="Welcome to Your Vue.js App"/>
  </div>
</template>

<script>
import HelloWorld from './components/HelloWorld.vue'

export default {
  name: 'App',
  components: {
    HelloWorld
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style> -->



