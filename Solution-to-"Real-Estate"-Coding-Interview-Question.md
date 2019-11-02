### Question
Given a 2D matrix of prices and a budget, find the biggest rectangular area you can purchase with the given budget.

### Brute-force Approach

Visit every possible rectangular areas in the given 2D array and find the biggest area that is under the given budget.
* Time complexity: O(n<sup>6</sup>)
* Space complexity: O(1)

```java
  
  private int solve(int[][] prices, int budget) {
    int biggestArea = Integer.MIN_VALUE;

    // First two loops determine the top-left corner of the rectangles.
    for (int x = 0; x < prices.length; x++) {
      for (int y = 0; y < prices[x].length; y++) {

        // The following two loops determine the width & height of the rectangles.
        for (int width = 1; width <= prices.length - x; width++) {
          for (int height = 1; height <= prices[x].length - y; height++) {

            // Compute the price of the given rectangle &
            // Determine whether to update the max area or not.
            int currentPrice = calculatePrice(prices, x, y, width, height);
            if (currentPrice <= budget) {
              int currentArea = width * height;
              biggestArea = Integer.max(biggestArea, currentArea);
            }
          }
        }
      }
    }

    return biggestArea;
  }
  
  // Calculates the price of the given rectangular area. 
  private int calculatePrice(int[][] prices, int x, int y, int width, int height) {
    int sum = 0;
    for (int i = 0; i < width; i++) {
      for (int j = 0; j < height; j++) {
        sum += prices[x + i][y + j];
      }
    }

    return sum;
  }
 
```

### Optimization on Price Calculation

Use dynamic programming to pre-compute prices. Improve the time complexity by trading off w/ space. 
* Time complexity: O(n<sup>4</sup>)
* Space complexity: O(n<sup>2</sup>)

```java
  
  private int solve(int[][] prices, int budget) {

    // This pre-computed prices will be used to calculate prices in the loops below.
    int[][] precomputedPrices = generatePrecomputedPrices(prices);
    int biggestArea = Integer.MIN_VALUE;

    // First two loops determine the top-left corner of the rectangles.
    for (int x = 0; x < prices.length; x++) {
      for (int y = 0; y < prices[x].length; y++) {

        // The following two loops determine the width & height of the rectangles.
        for (int width = 1; width <= prices.length - x; width++) {
          for (int height = 1; height <= prices[x].length - y; height++) {

            // Compute the price of the given rectangle &
            // Determine whether to update the max area or not.
            int currentPrice = calculatePrice(precomputedPrices, x, y, width, height);
            if (currentPrice <= budget) {
              int currentArea = width * height;
              biggestArea = Integer.max(biggestArea, currentArea);
            }
          }
        }
      }
    }

    return biggestArea;
  }

  // Calculates the price of the given rectangular area with the pre-computed prices.
  private int calculatePrice(int[][] precomputedPrices, int x, int y, int width, int height) {
    int totalPrice = precomputedPrices[x + width - 1][y + height - 1];
    if (x > 0) totalPrice -= precomputedPrices[x - 1][y + height - 1];
    if (y > 0) totalPrice -= precomputedPrices[x + width - 1][y - 1];
    if (x > 0 && y > 0) totalPrice += precomputedPrices[x - 1][y - 1];

    return totalPrice;
  }

  // Compute prices of rectangles w/ a fixed top-left corner as (0,0).
  private int[][] generatePrecomputedPrices(int[][] prices) {
    int[][] precomputedPrices = new int[prices.length][prices[0].length];

    // Pre-compute the first row.
    precomputedPrices[0][0] = prices[0][0];
    for (int x = 1; x < precomputedPrices.length; x++) {
      precomputedPrices[x][0] = precomputedPrices[x - 1][0] + prices[x][0];
    }

    // Pre-compute the first column
    for (int y = 1; y < precomputedPrices[0].length; y++) {
      precomputedPrices[0][y] = precomputedPrices[0][y - 1] + prices[0][y];
    }

    // Pre-compute the rest.
    for (int x = 1; x < precomputedPrices.length; x++) {
      for (int y = 1; y < precomputedPrices[x].length; y++) {
        precomputedPrices[x][y] =
            precomputedPrices[x - 1][y]
                + precomputedPrices[x][y - 1]
                - precomputedPrices[x - 1][y - 1]
                + prices[x][y];
      }
    }

    return precomputedPrices;
  }
 
```

### Further Optimization

Is it required to visit every single rectangles in a grid? Is it possible to skip some rectangles? 
Depending on how you decide to skip some rectangles, you can improve the time complexity from O(n<sup>4</sup>) to either **O(n<sup>3</sup>)** or **O(n<sup>3</sup>lgn)**
