# ==============================================================================
# Stage 1: Descarga de dependencias y ejecución de pruebas unitarias (IE7)
# ==============================================================================
FROM maven:3.9.9-eclipse-temurin-21-alpine AS test

WORKDIR /app

# Copiar primero el descriptor Maven para aprovechar la caché de capas de Docker
COPY pom.xml .
RUN mvn -B dependency:go-offline

# Copiar el código fuente y ejecutar las pruebas unitarias dentro del contenedor
COPY src ./src
RUN mvn -B test

# ==============================================================================
# Stage 2: Empaquetado del JAR ejecutable
# ==============================================================================
FROM test AS builder

RUN mvn -B package -DskipTests && \
    mv target/*.jar target/app.jar

# ==============================================================================
# Stage 3: Imagen final de ejecución (mínima y sin usuario root - IE6 / IE8)
# ==============================================================================
FROM eclipse-temurin:21-jre-alpine AS runtime

WORKDIR /app

# Actualizar paquetes del SO para corregir CVEs y crear usuario sin privilegios
RUN apk upgrade --no-cache && \
    addgroup -S appgroup && \
    adduser -S appuser -G appgroup

COPY --from=builder --chown=appuser:appgroup /app/target/app.jar /app/app.jar

USER appuser

ENV SERVER_PORT=9004 \
    JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"

EXPOSE 9004

HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
    CMD wget -q --spider http://localhost:${SERVER_PORT}/ || exit 1

ENTRYPOINT ["sh", "-c", "exec java ${JAVA_OPTS} -jar /app/app.jar"]
