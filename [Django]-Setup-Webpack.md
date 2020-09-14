Tidak perlu menggunakan django package `webpack-django-loader`. Setup webpack dilakukan secara manual saja.

Buat file `package.json`
```
$ npm init
```

Install npm package untuk development
```
$ npm install --save-dev @babel/core @babel/preset-env babel-loader webpack webpack-cli copy-webpack-plugin
```

Install npm package yang dibutuhkan (sesuai yang dibutuhkan) dan menghasilkan folder `./node-modules`
```
$ npm install jquery bootstrap popper.js
```

Tambahkan `scripts` ke dalam file `package.json` untuk menjalankan perintah webpack melalui command `npm run watch`.
```
// package.json
{
  "dependencies: {
    // ex: jquery, popper, bootstrap
  },
  "devDependencies: {
    // ex: webpack, webpack-cli
  },
  "scripts": {
    "watch": "webpack"
  }
}
```

Buat file `./webpack.config.js`. Untuk path output, sesuaikan dengan django project masing-masing. Lihat wiki untuk penamaan struktur file dan folder Django (TODO).
```
const path = require('path');
const CopyPlugin = require('copy-webpack-plugin');

module.exports = {
  // set "development" atau "production"
  mode: "development",
  // selalu memonitor perubahan javascript dan menjalankan transpile
  watch: true,
  // key sebagai output name file, value sebagai path/to/file
  entry: {
    'materiil/materiil-list.js': './resources/js/inventory/materiil/materiil-list.js',
  },
  // output path
  output: {
    filename: '[name].js',
    path: path.resolve(__dirname, 'inventory/static/inventory/dist'),
  },
  plugins: [
    // copy third party package to destination folder
    new CopyPlugin({
      patterns: [
        { from: './node_modules/jquery/dist/jquery.min.js', to: './vendors/jquery/jquery.min.js' },
        { from: './node_modules/bootstrap/dist/css/bootstrap.min.css', to: './vendors/bootstrap/bootstrap.min.css' },
        { from: './node_modules/bootstrap/dist/js/bootstrap.min.js', to: './vendors/bootstrap/bootstrap.min.js' }
      ]
    })
  ]
};
```

Jalankan perintah
```
$ npm run watch
```