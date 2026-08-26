Helm is the package manager for Kubernetes, allowing you to easily discover, share, and build software for your clusters.


### Linux / macOS (Universal Script)

If you aren't using a package manager, Helm provides an automated installer script that works on most Linux and macOS systems.

1. **Download the Script:**
Fetch the script directly from Helm's official repository:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3

```


2. **Make it Executable:**
Change the file permissions so the script can run:

```bash
chmod 700 get_helm.sh

```


3. **Run the Installation:** May require sudo privileges.
Execute the script to install the Helm binary to your system:

```bash
./get_helm.sh

```


---

### Verify the Installation

Once installed, verify that Helm is ready to use by checking its version:

```bash
helm version

```

> **Note:** To actually deploy applications with Helm, you will need access to a Kubernetes cluster and a configured `kubeconfig` file (usually located at `~/.kube/config`). Helm automatically uses your current Kubernetes context.

The Chart File Structure
A chart is organized as a collection of files inside of a directory. The directory name is the name of the chart (without versioning information). Thus, a chart describing WordPress would be stored in a wordpress/ directory.





Inside of this directory, Helm will expect a structure that matches this:

wordpress/
  Chart.yaml          # A YAML file containing information about the chart
  LICENSE             # OPTIONAL: A plain text file containing the license for the chart
  README.md           # OPTIONAL: A human-readable README file
  values.yaml         # The default configuration values for this chart
  values.schema.json  # OPTIONAL: A JSON Schema for imposing a structure on the values.yaml file
  charts/             # A directory containing any charts upon which this chart depends.
  crds/               # Custom Resource Definitions
  templates/          # A directory of templates that, when combined with values,
                      # will generate valid Kubernetes manifest files.
  templates/NOTES.txt # OPTIONAL: A plain text file containing short usage notes
