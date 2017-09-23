image: node:6.9.4
clone:          
  depth: full   
  
pipelines:
  default:
    - step:        
        script:
          - npm install
          - git push https://heroku:$HEROKU_API_KEY@git.heroku.com/$HEROKU_APP_NAME.git master
          - echo "Clone all the things!"