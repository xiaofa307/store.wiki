    public class ThreadTestClass implements Runnable{

    public void run() {
        System.out.println(Thread.currentThread());
        try {
            Thread.sleep(1500);
        } catch (InterruptedException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) throws Exception_Exception {
            ExecutorService es = new ThreadPoolExecutor(3, 15, 20, TimeUnit.SECONDS,new LinkedBlockingQueue<Runnable>(30));
            ThreadTestClass tt = new ThreadTestClass();
            ThreadTestClass tt2 = new ThreadTestClass();
            ThreadTestClass tt3 = new ThreadTestClass();
            ThreadTestClass tt4 = new ThreadTestClass();
            ThreadTestClass tt5 = new ThreadTestClass();
            es.execute(tt);
            es.execute(tt2);
            es.execute(tt3);
            es.execute(tt4);
            es.execute(tt5);
    }

    }


    Thread[pool-1-thread-1,5,main]
    Thread[pool-1-thread-2,5,main]
    Thread[pool-1-thread-3,5,main]
    'sleep'
    Thread[pool-1-thread-3,5,main]
    Thread[pool-1-thread-1,5,main]
