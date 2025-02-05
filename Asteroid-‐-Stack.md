class Solution {
    public static int[] asteroidCollision(int N, int[] asteroids) {
        // code here
        
        Stack<Integer> st = new Stack<>();
        
        for(int asteroid : asteroids){ 
            while(!st.isEmpty() && asteroid < 0 && st.peek() > 0){
                int top = st.pop();
                
                if(Math.abs(top) > Math.abs(asteroid)){
                    st.push(top);
                    asteroid = 0;
                }
                else if(Math.abs(top) == Math.abs(asteroid)){
                    asteroid = 0;
                }
            }
            if(asteroid != 0){
                st.push(asteroid);
            }
        }
        
        int[] res = new int[st.size()];
        
        for(int i=res.length-1;i>=0;i--){
            res[i] = st.pop();
        }
        return res;
        
        
    }
}

https://www.geeksforgeeks.org/problems/asteroid-collision/1