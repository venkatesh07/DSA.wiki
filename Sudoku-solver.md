class Solution {
    // Function to find a solved Sudoku.
    static void solveSudoku(int[][] mat) {
        // code here
        solve(mat);
    }
    
    static boolean solve(int[][] mat){
        for(int i=0;i<mat.length;i++){
            for(int j=0;j<mat[0].length;j++){
                if(mat[i][j] == 0){
                    for(int num=1;num<=9;num++){
                        if(isValid(mat, i, j, num)){
                            mat[i][j] = num;
                            if(solve(mat)){
                                return true;
                            }
                            mat[i][j] = 0;
                        }
                    }
                    return false;
                }
            }
        }
            return true;

    }

 
  static boolean isValid(int[][] mat, int row, int col, int num){
      
      for(int i=0;i<9;i++){
          if(mat[row][i] == num){
              return false;
          }
          if(mat[i][col] == num){
              return false;
          }
          int subRow = 3 * (row / 3) + i / 3;  
          int subCol = 3 * (col / 3) + i % 3;
          if (mat[subRow][subCol] == num) {
          return false;
          }
      }
      return true;
  }
  
}

//
When i = 0 → Check mat[3 + 0/3][3 + 0%3] → mat[3][3]
When i = 1 → Check mat[3 + 1/3][3 + 1%3] → mat[3][4]
When i = 2 → Check mat[3 + 2/3][3 + 2%3] → mat[3][5]
When i = 3 → Check mat[3 + 3/3][3 + 3%3] → mat[4][3]
When i = 4 → Check mat[3 + 4/3][3 + 4%3] → mat[4][4]
When i = 5 → Check mat[3 + 5/3][3 + 5%3] → mat[4][5]
When i = 6 → Check mat[3 + 6/3][3 + 6%3] → mat[5][3]
When i = 7 → Check mat[3 + 7/3][3 + 7%3] → mat[5][4]
When i = 8 → Check mat[3 + 8/3][3 + 8%3] → mat[5][5]
