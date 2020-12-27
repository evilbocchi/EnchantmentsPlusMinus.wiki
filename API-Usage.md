**API Usage**  

Before using the API, you must first download the API.  
You can download it here: https://www.spigotmc.org/resources/enchantments.86901  

You will need:  
Eclipse (or any java ide)  
Enchantments+- API  
Spigot JAR  
Java Programming Experience  

**Creating your first enchant**  

Step 1: Create a new Java Project.  

Step 2: In your Build Path, go to Add External JARs and choose the EPS Jar and a Spigot JAR (must be 1.13+)  

Step 3: Create a new package with any name and create a class within it.  

Step 4: Extend JavaPlugin and make an onEnable method.  

    package org.myname.mypackage;

    import org.bukkit.plugin.java.JavaPlugin;

    public class Main extends JavaPlugin {

        @Override
	    public void onEnable()
	    {
		
	    }
    }


Step 5: Create another class called CustomEnchants, extend EnchantRegisterer (or create one) and add a static void to register enchants in your plugin.  

    package org.myname.mypackage;

    import org.bukkit.enchantments.Enchantment;
    import org.whyisthisnecessary.eps.EnchantRegisterer;

    public class CustomEnchants extends EnchantRegisterer {
            
            // You can also do EnchantRegisterer e = new EnchantRegisterer() if you don't want to extend

	    public static final Enchantment MYFIRSTENCHANT = wrapEnchant("myfirstenchant", "MyFirstEnchant", 10);
            //                                               wrapEnchant(Coded name, Display name, Max Level)
	
	    public static void register() // This can be called to register enchants. You can't use an enchant if it is not registered.
	    {
	    	    register(MYFIRSTENCHANT);
	    }
    }

Step 6: Register your enchants in your main class.  

    package org.myname.mypackage;

    import org.bukkit.plugin.java.JavaPlugin;

    public class Main extends JavaPlugin {

        @Override
	    public void onEnable()
	    {
		CustomEnchants.register();
	    }
    }

Step 7: Now for coding the enchantments! Let's say we want to be applied to swords. It will give a player x tokens every time they hit something.  
Step 7.1: Create a new class and make it happen.

    package org.myname.mypackage;

    import org.bukkit.Bukkit;
    import org.bukkit.entity.Player;
    import org.bukkit.event.EventHandler;
    import org.bukkit.event.Listener;
    import org.bukkit.event.entity.EntityDamageByEntityEvent;
    import org.bukkit.inventory.ItemStack;
    import org.bukkit.inventory.meta.ItemMeta;
    import org.whyisthisnecessary.eps.EnchantHandler;

    public class EnchantProcessor extends EnchantHandler implements Listener {

	public EnchantProcessor(PackMain plugin) {
		super(plugin);
                autoFillEnchantConfig(CustomEnchants.MYFIRSTENCHANT, "Gives you tokens every time you hit something!", 150); 
                // Automatically fills the max level, upgrade icon, upgrade description, cost values and scrap values for you.
                // Without adding this, you will receive NullPointerException when trying to open the enchant GUI.
		setDefaultEnchantValue(CustomEnchants.MYFIRSTENCHANT, "tokensgiven", "%lvl%"); 
                // Sets the default "tokensgiven" in the config as "%lvl%".
		Bukkit.getPluginManager().registerEvents(this, plugin); // Register events in your class.
	}

	@EventHandler
	public void onEntityDamageByEntity(EntityDamageByEntityEvent e) // Fires every time an entity gets damaged.
	{
            if (e.getDamager() instanceof Player)
            {
                Player p = (Player) e.getDamager();
                double tokensgiven = getValue(CustomEnchants.MYFIRSTENCHANT, piece.getEnchantmentLevel(CustomEnchants.MYFIRSTENCHANT), "tokensgiven");
                // Gets the value of "tokensgiven" from the config. getValue(Enchant enchant, Integer enchlvl, String valuename);
                ChangeTokens(p, (int) tokensgiven);
                // Changes the player's tokens by tokensgiven.
            }
        }

Step 8: Call the class in your main class.  

    package org.myname.mypackage;

    import org.bukkit.plugin.java.JavaPlugin;

    public class Main extends JavaPlugin {

        @Override
	    public void onEnable()
	    {
		CustomEnchants.register();
                new EnchantProcessor(this);
	    }
    }

Step 9: Enjoy your new enchant! Just export the project and place it in the /EnchantmentsPlusMinus/packs/ folder to register it as a pack.