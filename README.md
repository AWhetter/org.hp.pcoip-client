# Teradici flatpak

This is a work in progress.
It currently does not work but I would love help getting it working.

## Getting Started

```bash
flatpak-builder --force-clean --user --install-deps-from=flathub --repo=repo --install builddir org.hp.pcoip-client.yaml
flatpak run --env=QT_DEBUG_PLUGINS=1 --env=LD_LIBRARY_PATH=/app/lib/x86_64-linux-gnu:/app/lib org.hp.pcoip-client
```

## License

This project is licensed under the MIT License.
See the `LICENSE.md <LICENSE.md>`_ file for details.
