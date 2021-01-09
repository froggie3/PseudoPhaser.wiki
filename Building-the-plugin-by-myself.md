# First

The plugins made with [Cabbage Frameworks](https://cabbageaudio.com/), like [ToneZ](https://www.retornz.com/plugins/tonez) are little bit  troublesome because it sometimes causes more problems than usual plugins coded in  plain C++.

However, you might avoid this by building this plugin by yourself. If you have downloaded and installed the plugin, and in case it won't work, please check these steps and build the plugin by yourself. It goes without saying everyone can do this.

# Steps

1. Download and install Cabbage Audio from [https://cabbageaudio.com/download/](https://cabbageaudio.com/download/) <br><br>
![](https://yokkin.com/wp-content/uploads/2021/01/20210106000732.png)

2. Clone the repository by clicking `Clone > Download ZIP` (Try `git clone` if you want）<br><br>
![](https://yokkin.com/wp-content/uploads/2021/01/20210105235252.png)

3. Extract the downloaded zip archive and start `Cabbage.exe`. Then open `PseudoPhaser.csd` from `File > Open Csound File...`

4. Choose the plugin type you like from `File > Export Plugin` and export it. Note that you are going to export it as an _**EFFECT**_<br><br>
![](https://yokkin.com/wp-content/uploads/2021/01/20210106000214.png)<br><br>
You have to export the plugin in the same directory as `.csd` file because the plugin looks for the directory under `/svg` contains some UI components<br><br>
![](https://yokkin.com/wp-content/uploads/2021/01/20210106121924.png)

5. Move the exported plugin and the `.csd` file which has the same filename as the plugin to these directories<br><br>
If you export the plugin as VST3, put the `.vst3` and `.csd` file on<br>
`C:\Program Files\Common Files\VST3` <br><br>
If you export it as VST3, put `.dll` and `.csd` file on<br>
`C:\Program Files\Steinberg\VSTPlugins`<br><br>

6. Check the folder that contains the plugin and scan it with your DAW<br><br>
![](https://yokkin.com/wp-content/uploads/2021/01/20210106002536.png)

7. Start the plugin if your DAW finishes finding it. And that displays like this<br><br>
![](https://yokkin.com/wp-content/uploads/2021/01/20210106000542.png)