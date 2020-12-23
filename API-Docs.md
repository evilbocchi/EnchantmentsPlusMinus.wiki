### **Want to make a custom enchant, but don't know how to use the API? Here are the docs for you!**

**public class EnchantRegisterer**

`No constructors`

`public static Enchantment wrapEnchant(String namespace, String name, Integer maxLvl)`  
Returns a new enchantment named **String name** with max level **Integer maxLvl**.  
**Integer maxLvl** does not set the maximum level in the configuration. It sets the level cap for its safe enchantment level.  

`public static boolean register(Enchantment enchant)`  
Registers **Enchantment enchant** and returns if the registration was successful.  



**public class EnchantHandler**

Constructor `public EnchantHandler(JavaPlugin plugin)`  
Note: Replace **JavaPlugin plugin** with your main class that extends JavaPlugin.

`public FileConfiguration getConfig()`  
Returns the config file for EPS.  

`public void setDefaultLangMessage(String msg, String text)`  
Sets the default **String msg** in lang.yml as **String text**.  
Example:  
`setDefaultLangMessage("messageoftheday", "Hello");`  
Output: (lang.yml)  
```
packs:
  examplepack:
    messageoftheday: Hello
```

`public void setLangMessage(String msg, String text)`  
Sets the **String msg** in lang.yml as **String text**, ignoring if there already is a defined message.

`public String getLangMessage(String msg)`  
Gets the **String msg** in lang.yml.

`public Double getChance(Enchantment enchant, Integer enchlvl)`  
Gets the chance of **Enchantment enchant** with enchant level **Integer enchlvl** in config.yml.  

`public Double getValue(Enchantment enchant, Integer enchlvl, String toget)`  
Gets the double **String toget** from **Enchantment enchant** and **Integer enchlvl** in config.yml.  

`public Object get(Enchantment enchant, String toget)`  
Gets the object **String toget** from **Enchantment enchant** in config.yml.  
Not meant for Integer values. To get an Integer value, use Double.valueof(getValue()).

`public Object getMiscValue(String path)`  
Gets the object **String path** from the misc list in config.yml.  

`public List<Material> getFortuneDrops()`  
Description: Returns the list of drops applied by fortune.  

`public void setDefaultCostType(Enchantment enchant, String type)`  
Description: Sets the default cost type of **Enchantment enchant** as **String type**.  

`public void setDefaultCostStartValue(Enchantment enchant, Integer value)`  
Description: Sets the default cost start value of **Enchantment enchant** as **Integer value**.  

`public void setDefaultCostValue(Enchantment enchant, Integer value)`  
Description: Sets the default cost value of **Enchantment enchant** as **Integer value**.

