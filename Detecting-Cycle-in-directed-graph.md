class Solution {
    // Function to detect cycle in a directed graph.
    public boolean isCyclic(int V, ArrayList<ArrayList<Integer>> adj) {
        // code here
        
        int[] vis = new int[V];
        int[] pathvis = new int[V];
        
        for(int i=0;i<V;i++){
            if(vis[i] == 0){
            if(check(i, adj, vis, pathvis) == true){
                return true;
            }
            }
        }
        return false;
    }
    
    public boolean check(int i, ArrayList<ArrayList<Integer>> adj, int[] vis, int[] pathvis){
        
        vis[i] = 1;
        pathvis[i] = 1;
        
        for(int it:adj.get(i)){
            if(vis[it] == 0){
                if(check(it, adj, vis, pathvis) == true){
                    return true;
                }
            }
            else if(pathvis[it] == 1){
                    return true;
                }
            
            
        }
            pathvis[i] = 0;
            return false;
        
    }
}

Link: https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1?page=1&category=Graph&sortBy=submissions