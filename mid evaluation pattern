import java.util.Scanner;
class Main
{
    public static void printPattern(int n)
    {
        int col;
        if(n % 2 == 1)
        {
            col = n*2 - 1;
            int a = 0;
            for(int i = 1; i <= n / 2 + 1; i++)
            {
                for(int j = 1; j <= col; j++)
                {
                    if(j >= n - a && j <= n + a)
                    {
                        System.out.print("*");
                    }
                    else
                    {
                        System.out.print(" ");
                    }
                }
                System.out.println();
                a += 2;
            }
            int b = 2;
            for(int i = 1; i <= n/2; i++)
            {
                for(int j = 1; j <= col; j++)
                {
                    if(j >= b + 1 && j <= col - b)
                    {
                        System.out.print("*");
                    }
                    else
                    {
                        System.out.print(" ");
                    }
                }
                System.out.println();
                b += 2;
            }
        }                
        else 
        {
            col = (n - 1)*2 - 1;
            int c = 0;
            for(int i = 1; i <= n/2; i++)
            {
                for(int j = 1; j <= col; j++)
                {
                    if(j >= n - 1 - c && j <= n - 1 + c)
                    {
                        System.out.print("*");
                    }
                    else
                    {
                        System.out.print(" ");
                    }
                }
                System.out.println();
                c += 2;
            }
            int d = 0;
            for(int i = 1; i <= n/2; i++)
            {
                for(int j = 1; j <= col; j++)
                {
                    if(j > d && j <= col - d)
                    {
                        System.out.print("*");
                    }
                    else
                    {
                        System.out.print(" ");
                    }
                }
                System.out.println();
                d += 2;
            }
        }
    }
    public static void main(String[] args)
    {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        printPattern(n);
    }
}
