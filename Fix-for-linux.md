# Fixing the latest version of EasyFivem on Linux

Because Linux has a strange way of saving npm packages we have to use this fix.

**Youtube tutorial:** https://www.youtube.com/watch?v=RJGFpg9Me7k

**Text tutorial:**
If you run EasyFivem on linux you should get this error:
![](https://cdn.discordapp.com/attachments/912726392557432842/1007771238371954828/unknown.png)

Copy the npm location, you'll need it later.
After copying the npm location, type `npm root -g` into the terminal. It should give you something like this:
![](https://cdn.discordapp.com/attachments/912726392557432842/1007772172950982767/unknown.png)
Now you need to go to this location and copy or cut the **addon** directory and paste it into the location that you copied earlier aka npm location.
Now if you type easyfivem into the terminal you should finally be able to create projects! 🎉