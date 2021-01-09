# First

The plugins made with [Cabbage Frameworks](https://cabbageaudio.com/), like [ToneZ](https://www.retornz.com/plugins/tonez) are little bit  troublesome because it sometimes causes more problems than usual plugins coded in  plain C++.

However, you might avoid this by building this plugin by yourself. If you have downloaded and installed the plugin, and in case it won't work, please check these steps and build the plugin by yourself. It goes without saying everyone can do this.

# Steps

1. Download and install Cabbage Audio from [https://cabbageaudio.com/download/](https://cabbageaudio.com/download/) 

   ![](https://yokkin.com/wp-content/uploads/2021/01/20210106000732.png)

2. Clone the repository by clicking `Clone > Download ZIP` (Try `git clone` if you want）

   ![](https://yokkin.com/wp-content/uploads/2021/01/20210105235252.png)

3. Extract the downloaded zip archive and start `Cabbage.exe`. Then open `PseudoPhaser.csd` from `File > Open Csound File...`

4. Choose the plugin type you like from `File > Export Plugin` and export it. Note that you are going to export it as an _**EFFECT**_

   ![](https://yokkin.com/wp-content/uploads/2021/01/20210106000214.png)

   You have to export the plugin in the same directory as `.csd` file because the plugin looks for the directory under `/svg` contains some UI components

   ![](https://yokkin.com/wp-content/uploads/2021/01/20210106121924.png)

5. Collect the exported file and make the directory and put them into: (but you should make folders for each if you export both VST2 and VST3)

   If you export as VST3:
   ```
   svg\PseudoPhaserTemplate.svg
   PseudoPhaser.vst3
   PseudoPhaser.csd
   ```
   Move the files above to `C:\Program Files\Common Files\VST3\PseudoPhaser`

   If you export as VST2:
   ```
   svg\PseudoPhaserTemplate.svg
   PseudoPhaser.dll
   PseudoPhaser.csd
   ```
   Move the files above to  `C:\Program Files\Steinberg\VSTPlugins\PseudoPhaser` or with regard to VST2 you can move them anywhere else

6. Check the folder that contains the plugin and scan it with your DAW

   ![](https://yokkin.com/wp-content/uploads/2021/01/20210106002536.png)

7. Start the plugin if your DAW finishes finding it. And that displays like this

   ![](https://yokkin.com/wp-content/uploads/2021/01/20210106000542.png)