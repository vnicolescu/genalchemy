# **GenAlchemy: Master Game Design & Technical Specification**

## **1\. Project Overview**

Title: GenAlchemy
Platform: Web (React Single Page Application).
Deployment Target: GitHub Pages (Must be client-side only, no backend server dependencies).
Core Concept: A pixel-art discovery and idle-clicker game where players explore biomes, discover generated artifacts, and merge them to reach higher tiers of rarity. The game balances active clicking with inventory management and automation.

## **2\. Technical Architecture & Constraints**

### **2.1 Framework**

* **Core:** React.
* **Styling:** Tailwind CSS.
* **Icons:** Lucide-React.
* **Storage:** LocalStorage (for saving progress/inventory).
* **Structure:** Single-file component structure (as per standard AI generation constraints) or modular if environment permits.

### **2.2 The "Generative" Architecture (Crucial)**

The game must be built with a **Service-Based Architecture** for item generation to allow for a future switch to Gemini API.

* **Current Mode (Beta):** MockGenerationService. Uses a pre-defined library of pixel-art assets and names.
* **Future Mode (Live):** AiGenerationService. Calls Gemini API to generate names and sprites on the fly.
* **Requirement:** The code must decouple the "Request Item" logic from the "Receive Item" logic.
  * **Crate Mechanic:** When a high-tier item is generated, it arrives as a "Crate".
  * **Loading State:** The Crate displays a progress bar (simulating API latency or "Decyphering").
  * **Result:** Once the timer/promise resolves, the crate opens to reveal the item.

## **3\. Visual & Audio Style**

### **3.1 Visuals**

* **Art Style:** High-quality Pixel Art.
* **Palette:** Harmonious, collectible aesthetics.
* **Item Backgrounds:** Items in the inventory must have a **thematic background** filling the entire slot (no white borders).
  * *Beach:* Sand texture.
  * *City:* Neon grid/asphalt.
  * *Jungle:* Dense leaves/dirt.
  * *Cosmos:* Starfield.
* **Tiers & Colors:**
  1. **Common:** White
  2. **Rare:** Blue
  3. **Epic:** Purple
  4. **Legendary:** Orange
  5. **Arcane:** Cyan
  6. **Mystical:** Green
  7. **Cosmic:** Iridescent (Rainbow/Shifting)

### **3.2 Audio**

* **Music:** 4 distinct theme songs, one for each biome (Relaxing Beach, Synthwave City, Tribal/Ambient Jungle, Ethereal Space).
* **SFX:**
  * Distinct, rewarding sounds for Merging (pitch/intensity increases with Tier).
  * Crate opening sounds.
  * UI interactions (Click, Sell, Equip).
* **Settings:** Options menu (Gear Icon) to toggle Music and SFX independently.

## **4\. Game Mechanics**

### **4.1 Biomes & Progression**

Players start at the Beach. Higher value inventory/net worth unlocks subsequent biomes.

1. **Sunny Beach** (Start) \-\> Items: Shells, Starfish, Driftwood.
2. **Neon City** (Unlockable) \-\> Items: Chips, Cyber-implants, Datapads.
3. **Deep Jungle** (Unlockable) \-\> Items: Exotic flora, Amber, Relics.
4. **Cosmos** (Endgame) \-\> Items: Asteroids, Alien tech, Nebulas.

### **4.2 Spawning Mechanics (The "Click")**

* **Manual Click:** Player clicks the main biome background.
* **Probability:** Not every click yields an item.
  * Base chance: \~1/56 to spawn a Common item.
  * Higher tiers have exponentially lower spawn rates (halved per tier).
* **Cursor:** Standard cursor (Requirements for shovel/pickaxe dropped for now).

### **4.3 Synthesis (Merging)**

* **Logic:** Combine 2 Identical Items of the Same Tier.
* **Outcome:**
  * **Success:** 1 Item of Next Tier (Quadratic scaling value).
  * **Failure:** A small chance to fail, resulting in "Trash" or a downgrade to Common tier.
* **Naming:** Items must have specific names (e.g., "Golden Shell") not generic "Artifact 001". Identical sprites with different names *cannot* merge.

### **4.4 Inventory Management (Game Loop)**

* **Win Condition:** Explore and unlock all biomes/tiers.
* **Fail State/Game Over:** The game effectively "pauses" or requires action when the **Inventory is Full**.
* **The Core Conflict:**
  * Automation fills the inventory fast.
  * Players must merge or sell items quickly to make space.
  * Incentive to *not* "Sell All" is the high value of high-tier items obtained via merging.

## **5\. Economy & Modules (The Shop)**

### **5.1 Currency**

* **Gems:** Earned by selling items.
* **Selling:**
  * "Sell All" button (bulk).
  * Individual Sell: Select an item \-\> Click "Sell" button (UI shows specific price).

### **5.2 Modules (Equipment)**

* **Slots:** 4 Module Slots available.
* **Restrictions:** Only **one of each type** can be equipped at a time.
* **Visuals:** Modules are **Red** items in the shop.
* **Upgrading:** Buying a duplicate module automatically upgrades the existing one to the next level.
* **Scaling:** Every level doubles the effect and doubles the price.

### **5.3 Module Types**

1. **Power Glove:** Manual clicks count as 2, 4, 8, 16... clicks.
2. **Auto-Bot:** Clicks the biome automatically (1/sec, 2/sec, 4/sec...).
3. **Fusion Chip:** Automatically merges compatible items in inventory (Speed doubles per tier).
4. **Incinerator:** Automatically sells/deletes "Trash" items.
5. **Quantum Manipulator:** Increases drop rate for items \>= Rare by 50% per tier.
6. **Cargo Bot:** Automatically opens/deciphers crates.
7. **Fusion Core:** Decreases chance of failed fusion by 50% per tier.

## **6\. UI/UX Specifics**

### **6.1 Inventory Interactions**

* **Drag & Drop Animation:**
  * On Click/Drag start: The item **shrinks**, detaches from the slot, and sticks to the cursor.
  * On Release: Snaps to new slot or merges.
* **Item Text:** Tier level (e.g., I, II, III, IV) must be displayed as a **Large Roman Numeral** on the item icon.

### **6.2 Discovery Card**

* Trigger: Appears **only** the first time a specific item type is discovered.
* Content: Large Sprite, Name, Lore/Description.
* Badge: Flashy "New\!" tag.
* Button: "Store" (closes the card and puts item in inventory).

### **6.3 Crates**

* High-tier items drop as "Crates" first.
* **Visuals:** Crates are themed by Zone (e.g., Driftwood crate, Cyber chest, Vine-covered box, Alien pod).
* **Interaction:** Click to open.
* **State:** Displays "Opening..." with a loading bar.

### **6.4 Shop UI**

* Separate tab/modal.
* Clearly displays price and module description.
* Modules must be distinguishable from standard inventory items.

## **7\. Implementation Checklist for Developer**

1. **Setup:** React \+ Vite (or similar) \+ Tailwind.
2. **Asset Library:** Pre-generate \~5-10 sprites per tier per biome (Use placeholder pixel art or generated arrays). Ensure backgrounds are integral to the sprite or rendered via CSS behind the transparent PNG.
3. **State Management:** Complex reducer needed to handle:
   * Inventory Array.
   * Bank (Gems).
   * Equipped Modules (Object/Map).
   * Unlocked Biomes.
4. **Game Loop:** requestAnimationFrame or setInterval hook for:
   * Auto-clicker execution.
   * Auto-merger execution.
   * Crate opening timers.
5. **Save System:** Persist State to localStorage on every change (throttle this to every 2-3 seconds).
6. **Audio System:** Simple context to play overlapping sounds (polyphony) for fast merging.
