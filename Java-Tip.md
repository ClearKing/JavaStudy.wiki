##### 在java中wait和sleep 方法的不同    
* wait会释放锁，而sleep一直持有锁，Wait通常用于线程间交互,sleep通常被用于暂停执行

##### 为什么我们调用start()方法时会执行run()方法，为什么我们不能直接调用run()方法？
* 当你调用`start()`方法时你将创建新的线程，并且执行在`run()`方法里面的代码。但是如果你直接调用run()方法，它不会创建新的线程也不会执行调用线程的代码

##### statement 和 preparedstatement 区别？
1. PreparedStatement是预编译的，对于批量处理可以大大提高效率，也叫jdbc的存储过程
2. 使用statement对象，在怼数据库只执行一次性存取的时候，用 Statement 对象进行处理。PreparedStatement对象的开销比Statement大，对于一次性操作并不会带来额外的好处。
3. statement每次执行sql语句，相关数据库都要执行sql语句的编译，preparedstatement是预编译得,preparedstatement支持批处理