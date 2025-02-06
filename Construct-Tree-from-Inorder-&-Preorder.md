Tree - POD

class Solution {
    public Node buildTree(int inorder[], int preorder[]) {
        // code here
        
        Map<Integer, Integer> map = new HashMap<>();
        
        for(int i=0;i<inorder.length;i++){
            map.put(inorder[i], i);
        }
        Node root =  buildTreeHelper(preorder, 0, preorder.length-1, inorder, 0, inorder.length-1, map);
        
        return root;
    }
    
    public Node buildTreeHelper(int preorder[], int prestart, int preend, int inorder[], int instart, int inend, Map<Integer, Integer> map)
    {
        
        if(prestart > preend || instart > inend) return null;
        
        Node node = new Node(preorder[prestart]);
        int start = map.get(node.data);
        int leftnum = start - instart;
        
        node.left = buildTreeHelper(preorder, prestart+1, prestart+leftnum, inorder, instart, start-1, map);
        node.right = buildTreeHelper(preorder, prestart+leftnum+1, preend, inorder, start+1, inend, map);
        
        
        return node;
        
        
    }
    
}

https://www.geeksforgeeks.org/problems/construct-tree-1/1