FROM node:18-alpine

WORKDIR /app

# Enable corepack and install pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

# Copy package files
COPY package.json pnpm-lock.yaml ./

# Install dependencies
RUN pnpm install --frozen-lockfile

# Copy the rest of the application
COPY . .

# Build Next.js application
RUN pnpm build

EXPOSE 3000

# Start the Next.js app
CMD ["pnpm", "start"]
