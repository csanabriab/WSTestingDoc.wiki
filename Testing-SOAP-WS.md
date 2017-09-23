Example:

http://www.dneonline.com/calculator.asmx

Testing Rest WS

https://tekhnetodo.herokuapp.com/api/values

https://tekhnetodo.herokuapp.com/api/lists

-- BuilPack
 https://github.com/jincod/dotnetcore-buildpack

-- Code
 public class Program
    {
        public static void Main(string[] args)
        {
            var config = new ConfigurationBuilder()
                .AddJsonFile("./appsettings.json")
                .AddCommandLine(args)
                .Build();
            var host = new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                .UseConfiguration(config)
                .UseIISIntegration()
                .UseStartup<Startup>()
                .Build();

            host.Run();
        }        
    }