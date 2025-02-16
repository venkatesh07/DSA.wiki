Flood fill Algorithm


////////////
////////////



class tuple{
    int first, second;
    tuple(int _first, int _second){
        this.first = _first;
        this.second = _second;
    }
}
class Solution {
    public int[][] floodFill(int[][] image, int sr, int sc, int newColor) {
        // Code here
        
        int n = image.length;
        int m = image[0].length;
        
        int oldcolor = image[sr][sc];
        
       if(oldcolor == newColor) return image;
        
        Queue<tuple> q = new LinkedList<>();
        
        q.add(new tuple(sr, sc));
        
        image[sr][sc] = newColor;
        
        int[] dr = {-1, 0, +1, 0}; 
        int[] dc = {0, +1, 0, -1};
        
        while(!q.isEmpty()){
            tuple curr = q.peek();
            q.remove();
            int r = curr.first;
            int c = curr.second;
            
            for(int i=0;i<4;i++){
                int newr = r + dr[i];
                int newc = c + dc[i];
                if(newr >= 0 && newr < n && newc >=0 && newc < m && image[newr][newc] == oldcolor){
                    image[newr][newc] = newColor;
                    q.add(new tuple(newr, newc));
                }
            }
            
        }
        return image;
        
    }
}

Link: https://www.geeksforgeeks.org/problems/flood-fill-algorithm1856/1?page=1&category=Graph&sortBy=submissions