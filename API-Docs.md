### **Want to make a custom enchant, but don't know how to use the API? Here are the docs for you!**

**public class EnchantRegisterer**

`No constructors`

`public static Enchantment wrapEnchant(String namespace, String name, Integer maxLvl)`  
Description: Returns a new enchantment named **String name** with max level **Integer maxLvl**  
Note: **Integer maxLvl** does not set the maximum level in the configuration. It sets the level cap for its safe enchantment level.  

`public static boolean register(Enchantment enchant)`  
Description: Registers **Enchantment enchant** and returns if the registration was successful.  

**public class EnchantHandler**

Constructor `public EnchantHandler(JavaPlugin plugin)`  
Note: Replace **JavaPlugin plugin** with your main class that extends JavaPlugin.

`public FileConfiguration getConfig()`  
Description: Returns the config file for EPS.  

`public void setDefaultLangMessage(String msg, String text)`
Description: Sets the default **String msg** in lang.yml as **String text**.  
Example:  
`setDefaultLangMessage("messageoftheday", "Hello");`  
Output: (lang.yml)  
    packs:
      examplepack:
        messageoftheday: Hello
