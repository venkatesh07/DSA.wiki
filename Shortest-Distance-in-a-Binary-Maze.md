Shortest Distance in a Binary Maze


class tuple{
    int first, second, third;
    tuple(int _first, int _second, int _third){
        this.first = _first;
        this.second = _second;
        this.third = _third;
    }
}

class Solution {

    int shortestPath(int[][] grid, int[] source, int[] destination) {

        // Your code here
        
        if((source[0] == destination[0]) && (source[1] == destination[1])) return 0;
        
        int r = grid.length;
        int c = grid[0].length;
        
        int[][] dist = new int[r][c];
        
        for(int i=0;i<r;i++){
            for(int j=0;j<c;j++){
                dist[i][j] = Integer.MAX_VALUE;
            }
        }
        
        Queue<tuple> q = new LinkedList<>();
       
       dist[source[0]][source[1]] = 0;
       
       q.add(new tuple(0, source[0], source[1]));
       
       int dr[] = {-1, 0, +1, 0};
       int dc[] = {0, +1, 0, -1};
       
       while(!q.isEmpty()){
           tuple curr = q.peek();
           q.remove();
           int distance = curr.first;
           int row = curr.second;
           int col = curr.third;
           
           for(int i=0;i<4;i++){
               int newr = row + dr[i];
               int newc = col + dc[i];
               
               if(newr >= 0 && newr < r && newc >=0 && newc < c && grid[newr][newc] == 1
                && distance + 1 < dist[newr][newc]){
                    dist[newr][newc] = distance + 1;
                    if(newr == destination[0] && newc == destination[1]){
                        return distance+1;
                    }
                    q.add(new tuple(distance+1, newr, newc));
                }
               
           }
           
           
       }
       return -1;
        
    }
}

Link: https://www.geeksforgeeks.org/problems/shortest-path-in-a-binary-maze-1655453161/1?page=2&category=Graph&sortBy=submissions