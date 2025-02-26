////////////
////////////
////////////
////////////


class Pair{
    int first;
    int second;
    Pair(int _first, int _second){
        this.first = _first;
        this.second = _second;
    }
}

class Solution {
    int minimumMultiplications(int[] arr, int start, int end) {
        
        if(start == end) return 0;
        
        Queue<Pair> q = new LinkedList<>();
        
        q.add(new Pair(start, 0));
        
        int[] dist = new int[100000];
        
        Arrays.fill(dist, Integer.MAX_VALUE);
        
        dist[start] = 0;
        
        int n = arr.length;
        
        int mod = 100000;
        
        while(!q.isEmpty()){
            Pair curr = q.peek();
            q.remove();
            int node = curr.first;
            int steps = curr.second;
            for(int i=0;i<n;i++){
                int num = (node * arr[i])%mod;
                if(steps + 1 < dist[num]){
                    dist[num] = steps + 1;
                    if(num == end) return steps+1;
                    q.add(new Pair(num, steps+1));
                }
            }
        }
        return -1;
    }
}
Link: https://www.geeksforgeeks.org/problems/minimum-multiplications-to-reach-end/1?utm_source=youtube&utm_medium=collab_striver_ytdescription&utm_campaign=minimum-multiplications-to-reach-end