# Friends Minecraft Server

A persistent Paper survival server with Geyser and Floodgate for Bedrock cross-play.

## Included

- Paper Minecraft Java server using the latest supported container version
- Geyser + Floodgate for supported Bedrock clients
- Survival mode, normal difficulty, and a 10-player limit
- Persistent world data in `./data`
- Modern Overworld generation, including terrain below Y=0

## Chromebook compatibility

This is a normal Java Edition server. Geyser lets compatible Bedrock clients connect; it does **not** make the server playable in a web browser.

If your Chromebook can only open websites and cannot install Minecraft or another compatible client, it cannot join this server directly. A browser Minecraft clone is a different platform and generally cannot connect to Paper servers. Do not bypass school device or network restrictions.

## Run the server

You need a computer or hosting provider that supports Docker and can keep the server running. GitHub stores this configuration; GitHub itself does not host the live Minecraft world.

1. Install Docker Engine or Docker Desktop on the host.
2. Download this repository.
3. In the project folder, run:

   ```sh
   docker compose up -d
   ```

4. Check startup logs:

   ```sh
   docker compose logs -f
   ```

5. Java players connect using the host address and TCP port `25565`.
6. Bedrock players connect using the same host address and UDP port `19132`.

The first start downloads the server and plugins. World data is stored in `data/` and survives container restarts. Back up that folder regularly.

## Hosting notes

- Allow inbound TCP `25565` for Java and UDP `19132` for Bedrock.
- Choose a host with persistent storage and UDP port forwarding.
- A home-hosted server may need router changes; only do this with the network owner's permission.
- Keep the server updated and share its address only with friends you trust.

## World depth

Minecraft 1.18 and newer generate the Overworld down to Y=-64 by default. No special depth plugin is needed.

## EULA

Before running, review the Minecraft EULA at https://www.minecraft.net/eula. Setting `EULA=TRUE` in the compose file indicates acceptance of that agreement.
