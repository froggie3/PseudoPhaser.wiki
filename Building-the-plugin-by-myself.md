# First

The plugins made with [Cabbage Frameworks](https://cabbageaudio.com/), like [ToneZ](https://www.retornz.com/plugins/tonez) are little bit  troublesome because it sometimes causes problem than usual plugins made with plain C++.

However, you might avoid this by building this plugin by yourself. If you have downloaded and installed the plugin, and in case it won't work, please check these steps and build the plugin. It goes without saying everyone can do this.

# Steps

1. Download and install Cabbage Audio from [https://cabbageaudio.com/download/](https://cabbageaudio.com/download/) 

![](https://yokkin.com/wp-content/uploads/2021/01/20210106000732.png)

2. Clone the repository by clicking `Clone > Download ZIP` (Try `git clone` if you want）

![](https://yokkin.com/wp-content/uploads/2021/01/20210105235252.png)

3. Extract the downloaded zip and start `Cabbage.exe`. And open `PseudoPhaser.csd` from `File > Open Csound File...`

4. Choose the plugin type you like from `File > Export Plugin` and export it. Note that you are going to export it as an ..... _**EFFECT**_

![](https://yokkin.com/wp-content/uploads/2021/01/20210106000212.png)

5. Move the exported plugin to these directries

If you export the plugin as VST3, put the `.vst3` file on

`C:\Program Files\Common Files\VST3` 

If you export it as VST3, move put `.dll` file on

`C:\Program Files\Steinberg\VSTPlugins`

6. Check the folder that contains the plugin and scan it with your DAW

![](https://yokkin.com/wp-content/uploads/2021/01/20210106002536.png)

7. Start the plugin if your DAW finishes finding it. And that displays like this.

![](https://yokkin.com/wp-content/uploads/2021/01/20210106000542.png)