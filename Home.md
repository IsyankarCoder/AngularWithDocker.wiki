 1. ng build  
 2. dotnet build
 3. docker build -t dockerangular
 4. docker run -d -p 6126:80 --name mypp666 dockerangular
 5. docker inspect -f "{{ .NetworkSettings.Networks.nat.IPAddress }}" mypp666 




 
