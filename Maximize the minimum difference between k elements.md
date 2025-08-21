Given an array arr[] of integers and an integer k, select k elements from the array such that the minimum absolute difference between any two of the selected elements is maximized. Return this maximum possible minimum difference.

Examples:
```
Input: arr[] = [2, 6, 2, 5], k = 3
Output: 1
Explanation: 3 elements out of 4 elements are to be selected with a minimum difference as large as possible. Selecting 2, 2, 5 will result in minimum difference as 0. Selecting 2, 5, 6 will result in minimum difference as 6 - 5 = 1.
```
```
Input: arr[] = [1, 4, 9, 0, 2, 13, 3], k = 4
Output: 4
Explanation: Selecting 0, 4, 9, 13 will result in minimum difference of 4, which is the largest minimum difference possible.
```

Constraints:
1 ≤ arr.size() ≤ 105
0 ≤ arr[i] ≤ 106
2 ≤ k ≤ arr.size() 

```cpp
class Solution {
  public:
  bool canPlace(vector<int>& arr, int k, int dist) {
        int count = 1;          
        int last = arr[0];       
        
        for (int i = 1; i < arr.size(); i++) {
            if (arr[i] - last >= dist) { 
                count++;
                last = arr[i];
            }
            if (count >= k) return true;  
        }
        return false;  
    }
    int maxMinDiff(vector<int>& arr, int k) {
        // code here
        int n = arr.size();
        sort(arr.begin(),arr.end());
        int s = 1,e = arr.back()-arr.front();
        int ans  = 0;
        while(s<=e){
            int mid = (s+e)/2;
            if(canPlace(arr,k,mid)){
                ans= mid;
                s = mid+1;
            }
            else{
                e = mid-1;
            }
        }
        return ans;
    }
};

```
 
