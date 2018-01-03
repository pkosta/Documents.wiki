> class inheritable {
>     public static void main(String[] args) {
>         Base bObject = new Derived();
>         bObject.printBase();
>     }
> }

> class Base {
>     public void printBase() {
>         System.out.println("Print Base");
>     }
> }

> class Derived extends Base {
>     public void printBase() {
>         System.out.println("Print Base - Derived");
>     }
> }

Output:
Print Base - Derived