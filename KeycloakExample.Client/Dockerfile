FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY ["KeycloakExample.Client/KeycloakExample.Client.csproj", "KeycloakExample.Client/"]

RUN dotnet restore "KeycloakExample.Client/KeycloakExample.Client.csproj"

COPY . .
WORKDIR "/src/KeycloakExample.Client"
RUN dotnet publish -c Release -o /app/publish /p:UseAppHost=false

# Serve with nginx
FROM nginx:alpine AS final
COPY --from=build /app/publish/wwwroot /usr/share/nginx/html
COPY --from=build /app/publish/wwwroot/appsettings.Docker.json /usr/share/nginx/html/appsettings.json
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
