## **Want to make a custom enchant, but don't know how to use the API? Here are the docs for you!**

### **Packages**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Package</th>
<th class="colLast" scope="col">Description</th>
</tr>
</thead>
<tbody>

<tr class="altColor">
<th class="colFirst" scope="row"><div>org.whyisthisnecessary.eps</div></th>
<td class="colLast">
<div class="block">The root package of the EPS API.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>org.whyisthisnecessary.eps.api</div></th>
<td class="colLast">
<div class="block">Classes relevant to the API.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>org.whyisthisnecessary.eps.command</div></th>
<td class="colLast">
<div class="block">Classes meant for commands in EPS. Should not be touched.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>org.whyisthisnecessary.eps.dependencies</div></th>
<td class="colLast">
<div class="block">Classes related to dependencies for EPS. Meant for easy access to Vault and PlaceholderAPI.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>org.whyisthisnecessary.eps.util</div></th>
<td class="colLast">
<div class="block">Classes meant for easy usage for the API.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>org.whyisthisnecessary.eps.visual</div></th>
<td class="colLast">
<div class="block">Classes related to visual tasks like GUI handling and enchantment lore writing. Should not be touched.</div>
</td>
</tr>

</tbody>
</table>

### **EnchantTools**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Method</th>
<th class="colLast" scope="col">Description</th>
</tr>
</thead>
<tbody>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Enchantment newEnchant(String namespace, String name, Integer maxLvl)</div></th>
<td class="colLast">
<div class="block">Returns a wrapped enchantment with the specified namespace, name and max level.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static boolean registerEnchant(Enchantment enchant)</div></th>
<td class="colLast">
<div class="block">Registers the specified enchant and returns if it was successful or not.</div>
</td>
</tr>

</tbody>
</table>

### **ConfigUtil**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Method</th>
<th class="colLast" scope="col">Description</th>
</tr>
</thead>
<tbody>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static FileConfiguration getConfig()</div></th>
<td class="colLast">
<div class="block">Returns the EPS FileConfiguration of config.yml.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Double getAutofilledDouble(Enchantment enchant, Integer enchlvl, String path)</div></th>
<td class="colLast">
<div class="block">Returns the value of the specified path of the specified enchant's file. Automatically fills %lvl% so you don't have to mess with script engines.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer getAutofilledInt(Enchantment enchant, Integer enchlvl, String path)</div></th>
<td class="colLast">
<div class="block">Returns the value of the specified path of the specified enchant's file. Automatically fills %lvl% so you don't have to mess with script engines.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Object get(Enchantment enchant, String path)</div></th>
<td class="colLast">
<div class="block">Returns the value of the specified path of the specified enchant's file. Can be casted, but gives an unchecked warning.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Boolean getBoolean(Enchantment enchant, String path)</div></th>
<td class="colLast">
<div class="block">Returns the value of the specified path of the specified enchant's file.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Boolean getEnchantKeyBoolean(Enchantment enchant, String enchkey)</div></th>
<td class="colLast">
<div class="block">Refer to getEnchantKey(). Does not need casting.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Object getMiscKey(String path)</div></th>
<td class="colLast">
<div class="block">Gets value from path from EPS config file. (remember to not put the "misc.[stuff]" part)</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void autoFillEnchantConfig(Enchantment enchant, String desc, Integer cost)</div></th>
<td class="colLast">
<div class="block">Automatically fills out max level, cost, scrap value and upgrade icon so you don't have to write as much lines.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultCostType(Enchantment enchant, String type)</div></th>
<td class="colLast">
<div class="block">Sets the cost type of the specified enchant to the specified type if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultCostStartValue(Enchantment enchant, Integer value)</div></th>
<td class="colLast">
<div class="block">Sets the cost start value of the sepcified enchant to the specified value if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultCostValue(Enchantment enchant, Integer value)</div></th>
<td class="colLast">
<div class="block">Sets the cost value of the specified enchant to the specified value if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultCostPrice(Enchantment enchant, Integer enchlvl, Integer price)</div></th>
<td class="colLast">
<div class="block">Sets the cost price of the specified enchant level of the specified enchant if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultCostMulti(Enchantment enchant, Double multi)</div></th>
<td class="colLast">
<div class="block">Sets the cost multiplier of the specified enchant to the specified multiplier if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultMaxLevel(Enchantment enchant, Integer level)</div></th>
<td class="colLast">
<div class="block">Sets the max level of the specified enchant to the specified level if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultScrapValue(Enchantment enchant, Integer value)</div></th>
<td class="colLast">
<div class="block">Sets the scrap value of the specified enchant to the specified value if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultUpgradeIcon(Enchantment enchant, Material icon)</div></th>
<td class="colLast">
<div class="block">Sets the upgrade icon of the specified enchant to the specified material if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultUpgradeIcon(Enchantment enchant, String material)</div></th>
<td class="colLast">
<div class="block">Sets the upgrade icon of the specified enchant to the specified material if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultUpgradeDesc(Enchantment enchant, String desc)</div></th>
<td class="colLast">
<div class="block">Sets the upgrade description of the specified enchant to the specified string if it isn't filled out.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefault(Enchantment enchant, String path, Object value)</div></th>
<td class="colLast">
<div class="block">Sets the specified enchant path of the specified enchant to the specified value.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultMiscKey(String path, Object value)</div></th>
<td class="colLast">
<div class="block">Sets the specified path in misc to the specified value.</div>
</td>
</tr>

</tbody>
</table>

### **VaultHook**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Method</th>
<th class="colLast" scope="col">Description</th>
</tr>
</thead>
<tbody>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Economy setupEconomy()</div></th>
<td class="colLast">
<div class="block">Sets up the Vault economy for EPS. By default, if Vault is already installed, it is automatically set up.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Economy getEconomy()</div></th>
<td class="colLast">
<div class="block">Returns the Vault Economy class.</div>
</td>
</tr>

</tbody>
</table>

### **DataUtil**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Method</th>
<th class="colLast" scope="col">Description</th>
</tr>
</thead>
<tbody>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static File getUserDataFile(String playername)</div></th>
<td class="colLast">
<div class="block">Gets the data file from the specified player name.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static File getUserDataFile(Player player)</div></th>
<td class="colLast">
<div class="block">Gets the data file from the specified player.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static String getUUID(String playername)</div></th>
<td class="colLast">
<div class="block">Gets the UUID of the specified player name./div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static String getUUID(Player player)</div></th>
<td class="colLast">
<div class="block">Gets the UUID of the specified player.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static boolean playerExists(String playername)</div></th>
<td class="colLast">
<div class="block">Returns if the specified player name has an existing data file.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void saveConfig(FileConfiguration config, File file)</div></th>
<td class="colLast">
<div class="block">Saves the specified FileConfiguration to the specified file. Mostly used for convenience.</div>
</td>
</tr>

</tbody>
</table>

### **LangUtil**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Method</th>
<th class="colLast" scope="col">Description</th>
</tr>
</thead>
<tbody>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static String getLangMessage(String langkey)</div></th>
<td class="colLast">
<div class="block">Gets the language message of the specified lang key.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setLangMessage(String langkey, String message)</div></th>
<td class="colLast">
<div class="block">Sets the specified langkey to the specified message.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void setDefaultLangMessage(String langkey, String message)</div></th>
<td class="colLast">
<div class="block">Sets the specified langkey to the specified message if it doesn't already exist.</div>
</td>
</tr>

</tbody>
</table>

### **TokenUtil**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Method</th>
<th class="colLast" scope="col">Description</th>
</tr>
</thead>
<tbody>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer changeTokens(String playername, Integer amount)</div></th>
<td class="colLast">
<div class="block">Changes the tokens of the specified player name to the specified amount. Returns the new amount of tokens the player has.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer changeTokens(Player player, Integer amount)</div></th>
<td class="colLast">
<div class="block">Changes the tokens of the specified player to the specified amount. Returns the new amount of tokens the player has.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer setTokens(String playername, Integer value)</div></th>
<td class="colLast">
<div class="block">Sets the tokens of the specified player name to the specified value.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer setTokens(Player player, Integer value)</div></th>
<td class="colLast">
<div class="block">Sets the tokens of the specified player to the specified value.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer getTokens(Player player)</div></th>
<td class="colLast">
<div class="block">Gets the tokens of the specified player.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer getTokens(String playername)</div></th>
<td class="colLast">
<div class="block">Gets the tokens of the specified player name.</div>
</td>
</tr>

</tbody>
</table>