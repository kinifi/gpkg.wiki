##Downloading Binaries

Download the Binaries from the Releases Tab on the Github homepage or [Here](https://github.com/kinifi/gpkg/releases)

##Alias'

OSX Instructions: 

1. First fire up your Terminal.app
2. In your terminal type: 
```
sudo nano ~/.bash_profile
```
This command will open a text editor and you can start adding your aliases
3. For this example, I will put alias for my gpkg binaries called "gpkg" so I can access it right away.. type this in the editor: 
```
alias htdocs="cd /Applications/XAMPP/htdocs/"
```
4. Now, close your terminal app and open it again so you can use your created alias shortcut. From our example we just need to type “gpkg" in terminal to see the alias take effect.
5. If you type your alias in your terminal and you see this error..
```
- bash: gpkg: command not found
```
6. Open up your terminal.app and type this command:
```
if [ -s ~/.bashrc ]; then
source ~/.bashrc;
```
7. Everything should be working now. Restart Terminal if you haven't already