### Traversy - how to setup Webpack for react application
1. npm init
2. npm install react
3. npm install react-dom
4. npm i --save-dev webpack webpack-dev-server webpack-cli
5. npm i --save-dev babel-core babel-loader babel-preset-env babel-preset-react html-webpack-plugin
6. webpack.config.js
```
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const CleanWebpackPlugin = require("clean-webpack-plugin");

const settings = {
    distPath: path.join(__dirname, "dist"),
    srcPath: path.join(__dirname, "src")
};

function srcPathExtend(subpath) {
    return path.join(settings.srcPath, subpath)
}

module.exports = (env, options) => {
    const isDevMode = options.mode === "development";

    return {
        devtool: isDevMode ? "source-map" : false,
        resolve: {
            extensions: [".ts", ".tsx", ".js"],
        },
        module: {
            rules: [
                {
                    test: /\.tsx?$/,
                    use: ["babel-loader", "ts-loader", "tslint-loader"]
                },
                {
                    test: /\.scss$/,
                    use: [
                        "style-loader",
                        {
                            loader: "css-loader",
                            options: {
                                sourceMap: isDevMode
                            }
                        },
                        {
                            loader: "postcss-loader",
                            options: {
                                plugins: [
                                    require("autoprefixer")()
                                ],
                                sourceMap: isDevMode
                            }
                        },
                        {
                            loader: "sass-loader",
                            options: {
                                sourceMap: isDevMode
                            }
                        }
                    ]
                },
                {
                    test: /\.(ttf|eot|woff|woff2)$/,
                    use: {
                        loader: "file-loader",
                        options: {
                            name: "fonts/[name].[ext]",
                        },
                    },
                },
                {
                    test: /\.(jpe?g|png|gif|svg|ico)$/i,
                    use: [
                        {
                            loader: "file-loader",
                            options: {
                                outputPath: "assets/"
                            }
                        }
                    ]
                }
            ]
        },
        plugins: [
            new CleanWebpackPlugin([settings.distPath], {
                verbose: true
            }),
            new HtmlWebpackPlugin({
                template: srcPathExtend("index.html")
            })
        ]
    };
};

```





* [WebPack For Beginners - Colt](https://www.youtube.com/watch?v=MpGLUVbqoYQ)
* Part 1
* Part 2 Installing and running webpack @8:22
* Github: https://github.com/Colt/webpack-demo-app.git

* (0:00:00) What Even Is Webpack?? 
* (0:08:12) Installing and Running Webpack and Webpack-CLI 
* (0:22:18) Imports, Exports, & Webpack Modules 
* (0:29:58) Configuring Webpack 
* (0:38:57) Loaders, CSS, & SASS 
* (0:53:55) Cache Busting and Plugins 
* (1:07:13) Splitting Dev & Production 
* (1:17:13) Html-loader, File-loader, & Clean-webpack 
* (1:28:17) Multiple Entrypoints & Vendor.js 
* (1:34:45) Extract CSS & Minify HTML/CSS/JS

* Code commits
1. 9:01 Initial app code, no webpack
