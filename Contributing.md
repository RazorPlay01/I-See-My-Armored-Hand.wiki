# Contributing

Thank you for your interest in contributing to ISMAH! We welcome contributions from the community to improve the mod and its compatibility with other mods.

## How to Contribute
1. **Report Issues**: Found a bug? Report it on our [GitHub Issues](https://github.com/RazorPlay01/I-See-My-Armored-Hand/issues) page.
2. **Suggest Features**: Have an idea for ISMAH? Share it on GitHub.
3. **Submit Pull Requests**:
   - Fork the repository.
   - Create a branch for your changes (`git checkout -b feature/your-feature`).
   - Commit your changes with clear messages.
   - Push to your fork and submit a pull request.

## Guidelines
- Follow the existing code style.
- Test your changes thoroughly, especially for rendering compatibility.
- Document any new features or API changes in the wiki.

## Adding Compatibility
To add support for a new mod:
1. Create a new class implementing `CustomArmorRenderer`.
2. Register it in `ISMAHNeoForge` with a mod check (`isModLoaded`).
3. Update the wiki's [Compatibility Examples](https://github.com/RazorPlay01/I-See-My-Armored-Hand/tree/1.21.(1)_multiloader/neoforge/src/main/java/com/github/razorplay01/ismah/compat) section.

---
[Back to Home](https://github.com/RazorPlay01/I-See-My-Armored-Hand/wiki)