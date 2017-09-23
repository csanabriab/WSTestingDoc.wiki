https://docs.google.com/document/d/1R72rDdePrgB7W2zr_BdUJblbfJxFRv5C8Fj4JHoE1t8/edit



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





###################################

# This is a sample build configuration for JavaScript.
# Check our guides at https://confluence.atlassian.com/x/14UWN for more examples.
# Only use spaces to indent your .yml configuration.
# -----
# You can specify a custom docker image from Docker Hub as your build environment.
image: node:6.9.4
clone:           # the 'clone' section 
  depth: full    # the depth, in this case the clone will contain last five commits
  
pipelines:
  default:
    - step:        
        script: # Modify the commands below to build your repository.
          - npm install
          - git push https://heroku:$HEROKU_API_KEY@git.heroku.com/$HEROKU_APP_NAME.git master
          - echo "Clone all the things!"

