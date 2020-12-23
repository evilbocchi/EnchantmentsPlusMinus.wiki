## **Want to make a custom enchant, but don't know how to use the API? Here are the docs for you!**

## **public class EnchantRegisterer**

`### **public static Enchantment wrapEnchant(String namespace, String name, Integer maxLvl)**  `
Description: Returned a new enchantment named **String name** with max level **Integer maxLvl**  
Note: **Integer maxLvl** does not set the maximum level in the configuration. It sets the level cap for its safe enchantment level.  

`### **public static boolean register(Enchantment enchant)**  `
Description: Registers **Enchantment enchant** and returns if the registration was successful.  

#### **public class EnchantHandler**