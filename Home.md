Welcome to the nativescript-yoonit-camera wiki!

# How to use a Pytorch model with Yoonit Camera
`setComputerVisionLoadModels` expects a local path to pytorch model, so is important to add the model to the final build. On Demo Vue there is an example of how to add a model to <a href="https://github.com/Yoonit-Labs/nativescript-yoonit-camera/blob/development/demo-vue/webpack.config.js#L308">final build</a> and how to <a href="https://github.com/Yoonit-Labs/nativescript-yoonit-camera/blob/development/demo-vue/app/components/App.vue#L169-L170">get it's path</a> and pass as a parameter. It's important to say that model addition to final build may differ based on webpack configuration and project settings.
