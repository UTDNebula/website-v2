# Website

The codebase for the official Nebula Labs website\(v2\).

## Contributing

We are always open to contributions to the project. If you would like to contribute and want some guidance on where to start, please join our [Discord](http://discord.utdnebula.com/).

### Getting Started

Please make sure you have at least [NodeJS v22](https://nodejs.org/en) or greater installed and [pnpm](https://pnpm.io/) installed before continuing.

Start by cloning the repository to your local machine.

```bash
git clone https://github.com/UTDNebula/website-v2.git --recurse-submodules
```

> [!NOTE]
> If you already cloned the repository but don't have the `src/nebula-library` folder, run the following command:
>
> ```bash
> git submodule update --init --recursive
> ```

Next, navigate to the project directory and install the dependencies.

```bash
cd website-v2
pnpm install
```

Finally, start the development server.

```bash
pnpm dev
```

### Nebula Library

When working in the `src/nebula-library` folder, you are working in a shared component library that is part of a nested Git repository.

To contribute to this folder, see the [Nebula Library documentation](./src/nebula-library/docs/Contributing.md)
