<script>
export default {
  onLaunch: function () {
    console.log('App Launch')
  },
  onShow: function () {
    console.log('App Show')
  },
  onHide: function () {
    console.log('App Hide')
  },
}
</script>

<style lang="scss">
/*每个页面公共css */
page {
  height: 100%;
  background-color: #0a0a14;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* PC 端隐藏底部 TabBar，移动端保留 */
@media screen and (min-width: 768px) {
  uni-tabbar,
  .uni-tabbar {
    display: none !important;
  }

  .uni-app--showtabbar uni-page-wrapper {
    height: 100% !important;
  }

  .uni-app--showtabbar uni-page-wrapper::after {
    display: none !important;
  }
}

/* 禁用按钮默认样式 */
button {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  background-color: transparent;
  line-height: normal;
  
  &::after {
    display: none;
  }
}
</style>
