public class CountWaysReachNthStair {
    /* Driver program to test above function */
    public static void main(String args[]) {
        int s = 5;
        System.out.println("Number of ways = " + countWays(s));
    }

    private static int countWays(int s) {
        if (s == 1 || s == 2)
            return s;
        else {
             int first = 1, second = 2, next=0;
             for(int i=2;i<s;i++){
                 next = first+second;
                 first = second;
                 second = next;
             }
             return next;
        }
    }
}