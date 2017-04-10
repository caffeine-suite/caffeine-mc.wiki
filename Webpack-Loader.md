##### Webpack - webpack.config.js
```javascript
module.exports = {
  module: {
    rules: [{
      test: /\.caf$/,
      use: ['caffeine-mc/webpack-loader']
    }]
  }
}
```