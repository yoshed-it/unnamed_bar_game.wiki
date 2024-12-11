# **Integrating ABV into the Drunk Mechanic**

---

## **How ABV Affects the Drunk Mechanic**

### **1. Intoxication Speed**
- **High ABV Liquors:**  
  - Drinks with higher ABV (e.g., bourbon, rum) increase the **Intoxication Bar** faster.  
  - Example: A 50% ABV bourbon adds 10 points to the bar, while a 40% vodka only adds 8 points.  
- **Low ABV Liquors:**  
  - Lighter drinks (e.g., tequila with soda, low-ABV cocktails) affect intoxication more slowly, allowing the player to maintain control longer.

---

### **2. Intoxication Threshold Adjustments**
- **Mixing Low and High ABV Drinks:**  
  - If the player mixes low- and high-ABV drinks during a shift, they might delay hitting critical Intoxication levels.  
  - Drinking multiple high-ABV cocktails back-to-back increases the chance of hitting **Wasted** or **Brownout** states rapidly.

---

### **3. Sobriety Recovery**
- **Higher ABV Increases Recovery Time:**  
  - Drinks with high ABV slow down the natural recovery rate of the Intoxication Bar.  
  - Low ABV drinks allow faster recovery when the player takes a break or drinks water.

---

### **4. ABV-Specific Effects on Drunken Behavior**
- **High ABV Liquors:**  
  - Faster key-binding swaps or mouse delays.  
  - Increased risk of triggering puking or blackouts.  
- **Low ABV Liquors:**  
  - Slower escalation of effects, allowing the player more time to recover.  

---

### **5. Strategic Drinking During Shifts**
- Players can strategically use ABV to manage Stress and Intoxication:  
  - **High ABV:** Quick Stress relief but a sharp rise in intoxication levels.  
  - **Low ABV:** Gradual Stress relief with more control over drunkenness.  

---

## **Suggested Mechanics for ABV Integration**

### **1. ABV Intoxication Points System**
- Each drink contributes a certain number of points to the **Intoxication Bar** based on its ABV:
  - Formula: **(ABV × Serving Size) ÷ Modifier**  
  - Example:
    - A 50% ABV bourbon served in 2 oz. increments adds more intoxication than a 40% vodka served in 1 oz. increments.  
    - If a modifier is 10:  
      - 50% ABV × 2 oz ÷ 10 = +10 Intoxication.  
      - 40% ABV × 1 oz ÷ 10 = +4 Intoxication.  

---

### **2. Cocktails and ABV Averaging**
- Mixed drinks calculate ABV based on their ingredients.  
  - Example: A rum punch with 50% rum and 30% fruit juice averages to **25% ABV**.

---

### **3. Tips for Managing ABV**
- Introduce **Water Breaks** or **Snack Consumption** as mechanics to reduce intoxication.  
  - Players might prioritize low-ABV drinks during busy shifts to avoid getting **Wasted** or **Brownout** states.  

---

## **Example in Gameplay**

### **Scenario: A Busy Shift**
1. Player drinks a **Thunder Reef Rum (38% ABV)** neat.  
   - Adds 7 points to Intoxication.  
2. They later drink a **Pathfinder Gin (47% ABV)** martini.  
   - Adds 9 points to Intoxication.  
3. Intoxication Bar hits **75% (Wasted State)**:  
   - Player experiences erratic movement and blurry vision.

## This is just a general idea... having two drinks during a shift without eating or drinking something to lower the effects of into is unrealistic for a bartender me thinks. Will need to work on the math and figure out the dirty details ##
---