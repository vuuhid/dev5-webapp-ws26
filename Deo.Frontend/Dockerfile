FROM mcr.microsoft.com/dotnet/sdk:9.0-alpine3.24 AS build-stage
WORKDIR /build
COPY . .
RUN dotnet publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0-alpine3.24
WORKDIR /app
COPY --from=build-stage /build/bin/Release/net9.0/publish .
ENTRYPOINT ["/app/Deo.Frontend"]

# docker build -t deo-frontend:latest .
# docker run --name deo-frontend -d --net deo-network -p 4000:4000 -e DEO_BACKEND_URL=http://deo-backend:5000 deo-frontend:latest --urls http://0.0.0.0:4000
# > /app/Deo.Frontend --urls http://0.0.0.0:4000