FROM mcr.microsoft.com/dotnet/sdk:9.0-alpine3.24 AS build-stage
WORKDIR /build
COPY . .
RUN dotnet publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0-alpine3.24
WORKDIR /app
COPY --from=build-stage /build/bin/Release/net9.0/publish .
ENTRYPOINT ["/app/Deo.Backend"]

# docker build -t deo-backend:latest .
# docker run --name deo-backend -d --net deo-network -p 5000:5000 deo-backend:latest --urls http://0.0.0.0:5000
# > /app/Deo.backend --urls http://0.0.0.0:5000