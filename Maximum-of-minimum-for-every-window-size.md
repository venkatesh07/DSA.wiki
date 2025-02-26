class Solution {
    public ArrayList<Integer> maxOfMins(int[] arr) {
        // Your code here
        

        int n = arr.length;
        
        int[] left = new int[n];
        int[] right = new int[n];
        int[] ans = new int[n+1];
        
        Stack<Integer> st = new Stack<>();
        
        
        //previous smaller element
        for(int i=0;i<n;i++){
            while(!st.isEmpty() && arr[st.peek()] >= arr[i]){
                st.pop();
            }
            left[i] = st.isEmpty() ? -1 : st.peek();
            st.push(i);
        }
        
        st.clear();
        //next smaller element
        for(int i=n-1;i>=0;i--){
            while(!st.isEmpty() && arr[st.peek()] >= arr[i]){
                st.pop();
            }
            right[i] = st.isEmpty() ? n : st.peek();
            st.push(i);
        }
        
        for(int i=0;i<n;i++){
            int windsize = right[i] - left[i] - 1;
            ans[windsize] = Math.max(ans[windsize], arr[i]);
        }
        
        for(int i=n-1;i>=0;i--){
            ans[i] = Math.max(ans[i], ans[i+1]);
        }
        
        ArrayList<Integer> list = new ArrayList<>();
        
        for(int i=1;i<=n;i++){
            list.add(ans[i]);
        }
        return list;
        
        
        
    }
}
link: https://www.geeksforgeeks.org/problems/maximum-of-minimum-for-every-window-size3453/1