# ArmStrong-Number
Java code for Armstrong numbers

public class ArmstrongNumber {

    public long armNum(int num){
        int digitCount=0;
        int t= num;
        long sum=0;
        while(t!=0){
            t= t/10;
            digitCount++;
        }
       while (num!=0){
           sum = (long) (sum + Math.pow(num%10,digitCount));
           num= num/10;
       }
       return sum;
    }
}

public class main {
    public static void main(String[] args) {
        int x = InputNumber.InputFunction();
        ArmstrongNumber ar = new ArmstrongNumber();
        long armNumber = ar.armNum(x);
        if (armNumber == x) {
            System.out.println("Armstrong Number of " + x + " is : " + armNumber);
        } else
            System.out.println("not an armstrong");
    }
}



