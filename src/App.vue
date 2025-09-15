<template>
  <div id="app">
    <div class="titile">作者:B站 Hacker吕小布</div>
    <div class="input">
      <div class="XML btn">
        <el-input type="textarea" :rows="5" placeholder="请粘贴整个fighter_config内容" v-model="XML">
        </el-input>
      </div>
      <div class="Num btn">
        每行个数:
        <el-input v-model="Num" type="number" placeholder="每行个数"></el-input>
      </div>
      <div class="btn">
        <el-select v-model="fightType" placeholder="请选择">
          <el-option v-for="e in options" :key="e" :label="e" :value="e">
          </el-option>
        </el-select>
      </div>
      <div class="btn">
        <el-button type="primary" @click="selectFun">转换成角色列表</el-button>
      </div>
    </div>

    <el-dialog title="转换成功" :visible.sync="dialogVisible" width="30%">
      <el-input type="textarea" :rows="8" v-model="selectXML">
      </el-input>
      <span slot="footer" class="dialog-footer">
        <el-button class="but" type="primary" @click="copy()" :data-clipboard-text="selectXML">点我复制</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import Clipboard from 'clipboard';
export default {
  name: 'App',
  data() {
    return {
      XML: "",
      Num: 15,
      fightType: 'char_list',
      dialogVisible: false,
      selectXML: "",
      options: ['char_list', 'assist_list'],
    }

  },
  methods: {
    selectFun() {
      // 将xml解析为我们需要的json对象
      let json = this.$x2js.xml2js(this.XML).fighter_config ? this.$x2js.xml2js(this.XML).fighter_config.fighter : this.$x2js.xml2js(this.XML).assist_config.fighter
      console.log(json);
      json = json.map(e => e._id)
      console.log(json);
      let result = []
      for (let i = 0; i < json.length; i += Number(this.Num)) {
        result.push(json.slice(i, i + Number(this.Num)));

      }
      var str = "";
      console.log(result);
      result.forEach((e, i) => {
        let itemStr = ""
        e.forEach((e2, i) => {
          e2 = `<item>${e2}</item>`
          itemStr += e2
        })
        e = `<row>${itemStr}</row>`
        str += e
      })
      this.selectXML = `<${this.fightType}>${str}</${this.fightType}>`
      this.dialogVisible = true
    },
    copy() {
      // 初始化 clipboard.js
      const clipboard = new Clipboard(".but");
      // 监听复制事件
      clipboard.on('success', () => {
        this.$message({
          message: '复制成功 快去粘贴吧',
          type: 'success'
        });
        this.selectXML = ""
        this.dialogVisible = false
      });

      clipboard.on('error', (e) => {
        this.$message({
          message: '复制失败 请手动复制',
          type: 'error'
        });
      });



    }
  },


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

  .titile {
    font-size: 26px;
    font-weight: 500;
  }

  .btn {
    margin: 15px;
    display: inline-block
  }

  .Num {
    width: 80px;
  }

  .XML {
    width: 30%;
  }
}
</style>
