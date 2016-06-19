## Keep O(1) previous states

### https://leetcode.com/problems/climbing-stairs/
```js
function climbStairs(n) {
    let prev = 0;
    let curr = 1;
    
    while (n--) {
        [curr, prev] = [curr + prev, curr];
    }
    
    return curr;
}
```

### https://leetcode.com/problems/house-robber/
```js
function rob(nums) {
    let prev = 0;
    let curr = 0;
    
    nums.map((v, i) => [curr, prev] = [Math.max(curr, prev + v), curr]);
    
    return curr;
}
```

## Keep O(n) previous states
### https://leetcode.com/problems/unique-binary-search-trees/
```js
function numTrees(n) {
    const res = Array(n + 1).fill(0).fill(1, 0, 1);
    
    for (let i = 1; i <= n; i++) {
        for (let j = 1; j <= i; j++) {
            res[i] += res[j - 1] * res[i - j];
        }
    }
    
    return res[n];
}
```

## Keep O(n * n) previous states
### https://leetcode.com/problems/edit-distance/
```js
function minDistance(word1, word2) {
    let rows = word1.length;
    let cols = word2.length;
    
    let matrix = Array(rows + 1).fill({}).map(r => []);
    
    for (let r = 0; r <= rows; r++) {
        matrix[r][0] = r;
        for (let c = 1; c <= cols; c++) {
            if (r === 0) {
                matrix[r][c] = c;
                continue;
            }
            
            matrix[r][c] = Math.min(
                matrix[r - 1][c] + 1,
                matrix[r][c - 1] + 1,
                matrix[r - 1][c - 1] + (word1[r - 1] === word2[c - 1] ? 0 : 1)
            );
        }
    }
    
    return matrix[rows][cols];
}
```