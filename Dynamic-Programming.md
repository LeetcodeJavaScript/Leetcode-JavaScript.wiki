# Dynamic Programming
## Keep O(1) previous states

### https://leetcode.com/problems/climbing-stairs/
```js
function climbStairs(n) {
    let curr = 1;
    let prev = 0;
    
    while (n--) {
        [curr, prev] = [curr + prev, curr];
    }
    
    return curr;
}
```