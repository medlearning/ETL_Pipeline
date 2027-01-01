ETL_Pipeline
Installation of Astro CLI (Linux Environment)

Follow these steps to install Astro CLI on Linux.

1. Install Astro CLI

Run the following command in your terminal:

bash
curl -sSL install.astronomer.io | bash -s

2. Configure the PATH

Add Astro CLI to your PATH:

bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc

3. Refresh the terminal configuration

Run:

bash
source ~/.bashrc

4. Verify the installation

Check the installed Astro CLI version:

bash
astro version


If the version is displayed, Astro CLI has been successfully installed.