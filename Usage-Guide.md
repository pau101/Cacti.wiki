## Overview
The Cacti API provides the ability for mods to construct their own categorization of their creative tabs.
## Using the Cacti API
To use the Cacti API with Gradle you can can add it as a dependency by including the following:
```gradle
repositories {
    maven {
        name = "ilexiconn"
        url = "http://maven.ilexiconn.net"
    }
}

dependencies {
    compile "com.pau101:cacti:1.0.0-1.10.2:dev"
}
```
### Examples
Below is an example of recreating how Cacti will construct a tab group for a mod with three tabs.
```java
if (Loader.isModLoaded("cacti")) {
	CactiAPI.categories()
		.withTabGroup("simplemod")
			.withTab(SimpleModTabs.BLOCKS)
			.withTab(SimpleModTabs.WEAPONS)
			.withTab(SimpleModTabs.MISCELLANEOUS);
}
```
The parameter into `withTabGroup` is the mod id and the class GreatModTabs' fields are the three CreativeTabs owned by the mod. It is recommended that the CactiAPI is used during the pre-initialization phase.

Below is an example of a more advanced categorization that the Cacti API wouldn't do naturally.
```java
if (Loader.isModLoaded("cacti")) {
	CactiAPI.categories()
		.withCategory("bigmod")
			.withTabGroup("blocks")
				.withTab(BigModTabs.BUILDING_BLOCKS)
				.withTab(BigModTabs.DECORATION_BLOCKS)
				.withTab(BigModTabs.STRUCTURE_BLOCKS)
				.withTab(BigModTabs.PLANT_BLOCKS)
				.end()
			.withTabGroup("combat")
				.withTab(BigModTabs.SHORT_RANGE_WEAPONS)
				.withTab(BigModTabs.LONG_RANGE_WEAPONS)
				.withTab(BigModTabs.SHIELDS)
				.withTab(BigModTabs.VEHICLES)
				.end()
			.withTabGroup("farming")
				.withTab(BigModTabs.PLANTS)
				.withTab(BigModTabs.FOOD)
				.withTab(BigModTabs.TOOLS);
}
```
In this example the mod category contains three subcategories. A category is an entry that contains subcategories or tab groups, and a tab group is an entry which only contains tabs.
The names that are displayed for each entry are localizated using a key that is comprised of the concatenation of all the parent categories and the entry's ids with a joining character of ".", where the root parent id is "categoryEntry".
Using the above example categorization the localization keys for the entries in order of appearance are:
```
categoryEntry.bigmod
categoryEntry.bigmod.blocks
categoryEntry.bigmod.combat
categoryEntry.bigmod.farming
```
