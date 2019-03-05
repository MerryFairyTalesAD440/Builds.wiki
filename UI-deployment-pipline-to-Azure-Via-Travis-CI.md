## Travis.YML

```
language: node_js
node_js: stable
sudo: required
dist: trusty
install:
  - npm cache verify
  - npm install
stages:
  - test
  - name: deployDev
    if: branch = develop
  - name: deployMaster
    if: branch = master
jobs:
  include:
    - stage: test
      script: 
      - npm run test:unit
    - stage: deployDev
      script:
      - npm run build
      - node travisCi/uploadDev.js
    - stage: deployMaster
      script:
      - npm run build
      - node travisCi/uploadMaster.js
```

I have configured a UI branch to run tests on Travis CI and create a production build of the vue site. Afterward Travis CI uploads the files to an azure storage blob storage container that can be accessed as a static website. What storage account the files get saved to is conditional on what branch is being updated. The only branches that upload to a storage account are Develop and Master.

## Travis Ci Output

The following is the output I receive when running a build of the code through Travis CI. It first installs node and npm. Once that is done it verifies the cache, and then installs all the build dependencies. Once it is ready it will run the Jest test we have setup. If successful Travis CI will then create a production version of the site files using the built in vue script 'npm run build'. This creates a folder called 'dist' in the project directory. Once this is prepared it will run upload.js to establish a connection to the azure storage API and then find and upload all files in the 'dist' directory to the '$web' container on my storage account.

```
Setting environment variables from repository settings
$ export ACCOUNT_KEY_DEV=[secure]
$ export ACCOUNT_NAME_DEV=[secure]
nvm.install
3.59s$ nvm install stable
Downloading and installing node v11.10.0...
Downloading https://nodejs.org/dist/v11.10.0/node-v11.10.0-linux-x64.tar.xz...
Computing checksum with sha256sum
Checksums matched!
Now using node v11.10.0 (npm v6.7.0)
$ node --version
v11.10.0
$ npm --version
6.7.0
$ nvm --version
0.34.0
install.1
0.69s$ npm cache verify
Cache verified and compressed (~/.npm/_cacache):
Content verified: 33 (184897 bytes)
Index entries: 48
Finished in 0.188s
install.2
25.20s$ npm install
> yorkie@2.0.0 install /home/travis/build/MerryFairyTalesAD440/UX-UI/node_modules/yorkie
> node bin/install.js
CI detected, skipping Git hooks installation
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.7 (node_modules/fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.7: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})
added 1463 packages from 915 contributors and audited 33814 packages in 24.69s
found 64 low severity vulnerabilities
  run `npm audit fix` to fix them, or `npm audit` for details
2.44s$ npm run test:unit
> ux-ui@0.1.0 test:unit /home/travis/build/MerryFairyTalesAD440/UX-UI
> vue-cli-service test:unit
PASS tests/unit/example.spec.js
  HelloWorld.vue
    ✓ renders props.msg when passed (21ms)
Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        1.515s
Ran all test suites.
The command "npm run test:unit" exited with 0.
9.83s$ npm run build
> ux-ui@0.1.0 build /home/travis/build/MerryFairyTalesAD440/UX-UI
> vue-cli-service build
-  Building for production...
 DONE  Compiled successfully in 7285ms6:57:27 PM
  File                                 Size               Gzipped
  dist/js/chunk-vendors.32b928ee.js    79.21 KiB          28.51 KiB
  dist/js/app.93674a32.js              4.75 KiB           1.66 KiB
  dist/css/app.89f5c7ad.css            0.33 KiB           0.23 KiB
  Images and other types of assets omitted.
 DONE  Build complete. The dist directory is ready to be deployed.
 INFO  Check out deployment instructions at https://cli.vuejs.org/guide/deployment.html
      
The command "npm run build" exited with 0.
3.05s$ node upload.js
Containers:
 - $web
Local file "./dist/favicon.ico" is uploaded
Local file "./dist/index.html" is uploaded
Local file "./dist/js/app.93674a32.js" is uploaded
Local file "./dist/js/app.93674a32.js.map" is uploaded
Local file "./dist/js/chunk-vendors.32b928ee.js" is uploaded
Local file "./dist/js/chunk-vendors.32b928ee.js.map" is uploaded
Local file "./dist/img/logo.82b9c7a5.png" is uploaded
Local file "./dist/css/app.89f5c7ad.css" is uploaded
Blobs in "$web" container:
 - css/app.89f5c7ad.css
 - css/app.f4a26fd5.css
 - favicon.ico
 - img/logo.82b9c7a5.png
 - index.html
 - js/app.3fc01bea.js
 - js/app.3fc01bea.js.map
 - js/chunk-vendors.32b928ee.js
 - js/chunk-vendors.32b928ee.js.map
Done
The command "node upload.js" exited with 0.
Done. Your build exited with 0.
```

## Azure Storage Account: Blob Storage Container

![](https://imgur.com/Z6uwbXM.jpg)

This is what the blobs look like on Azure storage. You can view the live site here:

Deployment Site: https://1boxtempbe5zic7cgmi2i.z5.web.core.windows.net/

My Branch: https://github.com/MerryFairyTalesAD440/UX-UI/tree/vueStarter

Time spent: 24 Hours

