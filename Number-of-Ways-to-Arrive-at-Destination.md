class Pair{
    long first;
    int second;
    Pair(long _first, int _second){
        this.first = _first;
        this.second = _second;
    }
}

class Solution {

    static int countPaths(int n, List<List<Integer>> roads) {
        
        if(n == 1) return 1;
        // Your code here
        ArrayList<ArrayList<Pair>> adj = new ArrayList<>();
        
        for(int i=0;i<n;i++){
            adj.add(new ArrayList<>());
        }
        
        int m = roads.size();
        
        for(int i=0;i<m;i++){
            adj.get(roads.get(i).get(0)).add(new Pair(roads.get(i).get(1), roads.get(i).get(2)));
            adj.get(roads.get(i).get(1)).add(new Pair(roads.get(i).get(0), roads.get(i).get(2)));
        }
        
    PriorityQueue<Pair> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a.first));
        
        long[] dist = new long[n];
        int[] ways = new int[n];
        
        Arrays.fill(dist, Long.MAX_VALUE);
        Arrays.fill(ways, 0);
        
        dist[0] = 0;
        ways[0] = 1;
        
        pq.add(new Pair(0, 0));
        int mod = (int)(1e9 + 7);
        
        while(!pq.isEmpty()){
            Pair curr = pq.poll();
        //    pq.remove();
            long dis = curr.first;
            int node = curr.second;
            
            for(Pair it:adj.get(node)){
                int adjnode = (int)it.first;
                int edis = it.second;
                if(dis + edis < dist[adjnode]){
                    dist[adjnode] = dis+edis;
                    pq.add(new Pair(dist[adjnode], adjnode));
                    ways[adjnode] = ways[node];
                }
                else if(dis + edis == dist[adjnode]){
                    ways[adjnode] = (ways[adjnode] + ways[node])%mod;
                }
            }
            
        }
        return ways[n-1]%mod;
    }
}

Link: https://www.geeksforgeeks.org/problems/number-of-ways-to-arrive-at-destination/1?page=2&category=Graph&sortBy=submissions