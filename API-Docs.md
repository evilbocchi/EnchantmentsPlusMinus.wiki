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

### **ConfigUtil**

<table>
<thead>
<tr>
<th class="colFirst" scope="col">Method</th>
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
<th class="colFirst" scope="row"><div>public static FileConfiguration getConfig()</div></th>
<td class="colLast">
<div class="block">Returns the EPS FileConfiguration of config.yml.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Double getEnchantKeyDouble(Enchantment enchant, Integer enchlvl, String enchkey)</div></th>
<td class="colLast">
<div class="block">Gets enchant key "enchkey" from the config file. Automatically fills %lvl% parameter with enchlvl.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Integer getEnchantKeyInt(Enchantment enchant, Integer enchlvl, String enchkey)</div></th>
<td class="colLast">
<div class="block">Refer to getEnchantKeyDouble().</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Object getEnchantKey(Enchantment enchant, String enchkey)</div></th>
<td class="colLast">
<div class="block">Gets enchant key "enchkey". Can be casted.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static String getEnchantKeyString(Enchantment enchant, String enchkey)</div></th>
<td class="colLast">
<div class="block">Refer to getEnchantKey(). Does not need casting.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Boolean getEnchantKeyBoolean(Enchantment enchant, String enchkey)</div></th>
<td class="colLast">
<div class="block">Refer to getEnchantKey(). Does not need casting.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static Object getMiscKey(String misckey)</div></th>
<td class="colLast">
<div class="block">Gets misc key from EPS config file.</div>
</td>
</tr>

<tr class="rowColor">
<th class="colFirst" scope="row"><div>public static void autoFillEnchantConfig(Enchantment enchant, String desc, Integer cost)</div></th>
<td class="colLast">
<div class="block">Automatically fills out max level, cost, scrap value and upgrade icon so you don't have to write as much lines.</div>
</td>
</tr>

</tbody>
</table>