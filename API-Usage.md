### Getting the Enchantments+- API


Before using the API, you must first download the API.  
You can download it here: https://www.spigotmc.org/resources/enchantments.86901  

You will need:  
Eclipse (or any java ide)  
Enchantments+- API  
Spigot JAR  
Java Programming Experience  



**Creating your first enchant**  

Step 1: Create a new Java Project.  

Step 2: In your Build Path, go to Add External JARs and choose the EPS Jar and a Spigot JAR (must be 1.12+)  

Step 3: Create a new package with any name and create a class within it.  

Step 4: Extend JavaPlugin and make an onEnable method.  

    public class Main extends JavaPlugin {

        @Override
	    public void onEnable()
	    {
		
	    }
    }


Step 5: Create another class called CustomEnchants and add a static void to register enchants in your plugin.  

    public class CustomEnchants {
         
	    public static final Enchantment MYFIRSTENCHANT = CustomEnchant.newEnchant("myfirstenchant", "MyFirstEnchant"); // Your new enchant name
	
	    public static void register() // This can be called to register enchants. You can't use an enchant if it is not registered.
	    {
	    	    CustomEnchant.registerEnchant(MYFIRSTENCHANT);
	    }
    }

Step 6: Register your enchants in your main class.  

    public class Main extends JavaPlugin {

        @Override
	    public void onEnable()
	    {
		CustomEnchants.register();
	    }
    }

Step 7: Now for coding the enchantments! Let's say we want to be applied to swords. It will give a player x tokens every time they hit something.  
Step 7.1: Create a new class and make it happen.

    public class EnchantProcessor implements Listener {

        private Main plugin;
        private EPSConfiguration config = null;

	public EnchantProcessor(Main plugin) {
                this.plugin = plugin;
                File file = new File(EPS.getEnchantsFolder(), "myfirstenchant.yml");
                if (!file.exists())
                    file.createNewFile();

                config = EPSConfiguration.loadConfiguration(file);
                // Load the configuration in, and start the action!
 
                config.autoFillEnchantConfig("Gives you tokens every time you hit something!", 150); 
                // Automatically fills the max level, upgrade icon, upgrade description, cost values and scrap values for you.
                // Without adding this, you will receive NullPointerException when trying to open the enchant GUI.

                if (!config.isSet("tokensgiven"))
		config.set("tokensgiven", "%lvl%"); 
                // Sets the default key "tokensgiven" in the config as "%lvl%".
                
                config.save(file);
                // Save your changes

		Bukkit.getPluginManager().registerEvents(this, plugin); 
                // Register events in your class.
	}

	@EventHandler
	public void onEntityDamageByEntity(EntityDamageByEntityEvent e) // Fires every time an entity gets damaged.
	{
            if (e.getDamager() instanceof Player)
            {
                Player p = (Player) e.getDamager();
                ItemMeta meta = p.getInventory().getItemInMainHand().getItemMeta();
                int tokensgiven = config.getAutofilledInt(meta.getEnchantLevel(CustomEnchants.MYFIRSTENCHANT), "tokensgiven");
                // Gets the int value of "tokensgiven" from the config by changing %lvl% to the level.
                
                EPS.getEconomy().changeBalance(p, tokensgiven);
                // Changes the player's tokens by tokensgiven.
            }
        }

Step 8: Call the class in your main class.  

    public class Main extends JavaPlugin {

        @Override
	    public void onEnable()
	    {
		CustomEnchants.register();
                new EnchantProcessor(this);
	    }
    }

Step 9: Enjoy your new enchant! Just export the project and place it in /plugins/ folder and enjoy your new enchant!