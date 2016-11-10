        SmartRoute是基于Dotnet Core设计的可运行在linux和windows下的服务通讯组件，其设计理念是去中心化和零配置即可实现服务通讯集群。SmartRoute是通过消息订阅的机制实现服务与服务之间的通讯，它可以让广播网段内所有服务器上的应用自动构建通讯集群； 而通讯集群完全是SmartRoute自动构建并不需要进行任何配置或安装中间服务。通过这种全新的通讯开发方式可以让开发者更轻松和简单地构建基于服务的集群通讯应用。
##　原理
        SmartRoute基于UDP广播的方式来发现网内相同集群名称的服务应用，当然应用是基于同一集群名称的情况下，会发起ＴＣＰ连接握手并进行验证，当验证通过后节点会建立的通讯关系。在同一集群里的任意一个节点产生的订阅都会同步到所有节点上。SmartRoute的网络节点是基于网状结构，并不需要中心服务维护，而这些特性都是自动化的开发人员完全不需要了解。
##　使用
        SmartRoute的使用并不会像传统网络程序那样构建服务，然后构建Client连接到相应服务那样复杂。在SmartRoute中不存在服务和客户端这一说法，任何节点即是服务的同时也是客户端；SmartRoute的消息是通过订阅来处理，只要记住对方的名称就可以向对方发送消息，你并不需要关注对方是在那个节点或服务上。
##　构建订阅
    SmartRoute默认会提供一个节点，主要是可以快速地构建通讯交互（如果怕和其他集群有冲突可以在打开默认节点之前修改一下它的Cluster和TokenKey）。
``` c#
     public class Program
    {
        static long mCount;
        public static void Main(string[] args)
        {
            INode node = NodeFactory.Default;
            node.Loger.Type = LogType.ALL;
            node.AddLogHandler(new SmartRoute.ConsoleLogHandler(LogType.ALL));
            node.Open();
            EventSubscriber henry = node.Register<EventSubscriber>("henry");
            henry.Register<User>(OnUser);
            henry.Register<Employee>(OnEmployees);
            Console.Read();
        }
        private static void OnEmployees(Message msg, Employee emp)
        {
            System.Threading.Interlocked.Increment(ref mCount);
            msg.Reply(Employee.GetEmployee());
        }
        private static void OnUser(Message msg, User user)
        {
            System.Threading.Interlocked.Increment(ref mCount);
            msg.Reply(new User { Name = "henry" });
        }
    }
```
        以上代码是注册一个名称为Henry的订阅，并向这个订阅注册两个消息处理方法；henry接收到相关消息会自动地把消息路由到方法上，可以通过调用Message.Reply即可以向发送者返回一个响应消息。
## 订阅,发现和推送消息
        接下来就构建别一个订阅，当发现henry这个订阅后向它发送一个消息；
``` c#
    public class Program
    {
        static long mCount;
        public static void Main(string[] args)
        {
            INode node = NodeFactory.Default;
            node.Loger.Type = LogType.ALL;
            node.AddLogHandler(new SmartRoute.ConsoleLogHandler(LogType.ALL));
            node.Open();
            EventSubscriber ken = node.Register<EventSubscriber>("ken");
            ken.Register<User>(OnUser);
            ken.Register<Employee>(OnEmployees);
            node.SubscriberRegisted = (n, s) =>
            {
                if (s.Name == "henry")
                {
                    ken.Publish("henry", Employee.GetEmployee());
                }
            };

            while (true)
            {
                Console.WriteLine(mCount);
                System.Threading.Thread.Sleep(1000);
            }
            Console.Read();
        }
       
        private static void OnEmployees(Message msg, Employee emp)
        {
            System.Threading.Interlocked.Increment(ref mCount);
            msg.Reply(Employee.GetEmployee());
        }
        private static void OnUser(Message msg, User user)
        {
            System.Threading.Interlocked.Increment(ref mCount);
            msg.Reply(Employee.GetEmployee());
        }
    }
```
    订阅代码都基于一致，同样注册一个ken订阅并注册相应消息的处理方法。
## 总结
    通过SmartRoute实现的通讯服务和传统的有很大差别，使用起来会变得更简单和透明。这种模式更像我们使用的ＭＱ方式，但SmartRoute的特别之处是不需要任何中间服务支持即可以进行交互，这样可以让应用构建会更简单灵活。不过现有SmartRoute的应用局限性只适应用于内部网服务交互，订阅方式也比较单一，后期也会加入一下多路订阅功能以便更好的适应不同的应用情况。
