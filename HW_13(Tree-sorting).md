# Tree sort

## Algorithm 
Tree sort is a sorting algorithm that is based on [Binary Search Tree](https://www.geeksforgeeks.org/binary-search-tree-set-1-search-and-insertion/) data structure. It first creates a binary search tree from the elements of the input list or array and then performs an in-order traversal on the created binary search tree to get the elements in sorted order.
* Step 1: Take the elements input in an array.
* Step 2: Create a Binary search tree by inserting data items from the array into the binary search tree.
* Step 3: Perform in-order traversal on the tree to get the elements in sorted order.
### Applications of Tree sort:
* Its most common use is to edit the elements online: after each installation, a set of objects seen so far is available in a structured program.
* If you use a splay tree as a binary search tree, the resulting algorithm (called splaysort) has an additional property that it is an adaptive sort, which means its working time is faster than O (n log n) for virtual inputs.

## Complexity Analysis:
Average Case Time Complexity: O(n log n) Adding one item to a Binary Search tree on average takes O(log n) time. Therefore, adding n items will take O(n log n) time.
Worst Case Time Complexity: O(n2). The worst case time complexity of Tree Sort can be improved by using a self-balancing binary search tree like Red Black Tree, AVL Tree. Using self-balancing binary tree Tree Sort will take O(n log n) time to sort the array in worst case. 
Auxiliary Space: O(n).

## Java implementation:

class Node{
  int value;
  Node left;
  Node right;
  Node(int value){
    this.value = value;
    left = null;
    right = null;        
  }
}

class Tree{
  Node node;
  Tree(int value){
    node = new Node(value);
  }
  public Node insert(Node node, int value){
    if(node == null){
      return new Node(value);
    }
    // Move to the left if passed value is 
    // less than the current node
    if(value < node.value){
      node.left = insert(node.left, value);
    }
    // Move to the right if passed value is 
    // greater than the current node
    else if(value > node.value){
      node.right = insert(node.right, value);
    }
    return node;
  }
    
  // For traversing in order
  public void inOrder(Node node){
    if(node != null){
      inOrder(node.left);
      System.out.print(node.value + " ");
      inOrder(node.right);
    }
  }
    
  public void inOrderDesc(Node node){
    if(node != null){
      inOrderDesc(node.right);
      System.out.print(node.value + " ");
      inOrderDesc(node.left);
    }
  }
}

public class TreeSort {    
  public static void main(String[] args) {
    int[] arr = {50, 30, 70, 15, 7, 62, 22, 35, 87, 22, 31};
    System.out.println("Original array- "+Arrays.toString(arr));
    Tree tree = new Tree(arr[0]);
    for(int num : arr){
        tree.insert(tree.node, num);
    }
    System.out.println("Sorted Array (Ascending)- ");
    tree.inOrder(tree.node);
    System.out.println();
    System.out.println("Sorted Array (Descending)- ");
    tree.inOrderDesc(tree.node);
  }
}

### Output:
Original array- [50, 30, 70, 15, 7, 62, 22, 35, 87, 22, 31]
Sorted Array (Ascending)- 
7 15 22 30 31 35 50 62 70 87 
Sorted Array (Descending)- 
87 70 62 50 35 31 30 22 15 7 

## Visual:
![](https://3.bp.blogspot.com/-EwFfgrFogd0/XFgD8tghZvI/AAAAAAAABL0/pqvTqDNtZ4cpdEIYbcy77xR5kpvegoTzQCLcBGAs/s1600/Binary%2BSearch%2BTree.png)
