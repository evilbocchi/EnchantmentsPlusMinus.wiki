### **Want to make a custom enchant, but don't know how to use the API? Here are the docs for you!**


### OLD DOCS (OUT OF ORDER)
/  

**public class EnchantRegisterer**

**Constructor:** `No constructors`

`public static Enchantment wrapEnchant(String namespace, String name, Integer maxLvl)`  
Returns a new enchantment named **String name** with max level **Integer maxLvl**.  
**Integer maxLvl** does not set the maximum level in the configuration. It sets the level cap for its safe enchantment level.  

`public static boolean register(Enchantment enchant)`  
Registers **Enchantment enchant** and returns if the registration was successful.  

/  
 
**public class EnchantHandler**

**Constructor:** `public EnchantHandler(JavaPlugin plugin)`  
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
Returns the list of drops applied by fortune.  

`public void setDefaultMaxLevel(Enchantment enchant, Integer level)`  
Sets the default max level for **Enchantment enchant** as **Integer level**.  

`public void setDefaultScrapValue(Enchantment enchant, Integer value)`  
Sets the default scrap value for **Enchantment enchant** as **Integer value**.

`public void setDefaultUpgradeIcon(Enchantment enchant, Material icon)`  
Sets the default upgrade icon for **Enchantment enchant** as **Material icon**.

`public void setDefaultUpgradeIcon(Enchantment enchant, String material)`  
Sets the default upgrade icon for **Enchantment enchant** as **String material**.

`public void setDefaultUpgradeDesc(Enchantment enchant, String desc)`  
Sets the default upgrade description for **Enchantment enchant** as **String desc**.

`public void setDefaultCostType(Enchantment enchant, String type)`  
Sets the default cost type of **Enchantment enchant** as **String type**.  

`public void setDefaultCostStartValue(Enchantment enchant, Integer value)`  
Sets the default cost start value of **Enchantment enchant** as **Integer value**.  

`public void setDefaultCostValue(Enchantment enchant, Integer value)`  
Sets the default cost value of **Enchantment enchant** as **Integer value**.

`public void setDefaultCostPrice(Enchantment enchant, Integer enchlvl, Integer price)`  
Sets the default cost price of enchantment level **Integer enchlvl** of **Enchantment enchant** as **Integer price**.

`public void setDefaultCostMulti(Enchantment enchant, Double multi)`  
Sets the default cost multiplier of **Enchantment enchant** as **Double multi**.

`public void setDefaultEnchantChance(Enchantment enchant, String chance)`  
Sets the default chance of **Enchantment enchant** as **String chance**.

`public void setDefaultEnchantValue(Enchantment enchant, String toset, Object value)`  
Sets the default **String toset** of **Enchantment enchant** as **Object value**.

`public void setDefaultMiscValue(String path, Object value)`  
Sets the default misc **String path** as **Object value**.  

`public void autoFillEnchantConfig(Enchantment enchant, String desc, Integer cost)`  
Automatically fills the default values for **Enchantment enchant**, although you still have to
fill out the description and cost. **Integer cost** is the start value, by the way.

`public void ChangeTokens(Player p, Integer amount)`  
Changes **Player p**'s tokens by **Integer amount**. **Integer amount** can be negative.

`public void SetTokens(Player p, Integer amount)`  
Sets **Player p**'s tokens to **Integer amount**. **Integer amount** can be negative, though why would you want to do that?

`public Integer GetTokens(Player p)`  
Returns **Player p**'s token count.

