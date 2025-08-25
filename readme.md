# Simpl-Open Architecture Model

Simpl-Open Architecture is modelled as ArchiMate diagrams, using [Archi](https://www.archimatetool.com/) as a tool and its [coArchi](https://github.com/archimatetool/archi-modelrepository-plugin/wiki) plugin is used to collaborate on the model.

The Archi model is versioned in this repository.

## How to use coArchi
### Pre-requisites
- Have git setup on your machine with access to code.europa.eu

### Procedure
1. Install Archi from https://www.archimatetool.com/download/
2. Install the coArchi plugin using the following guide: https://github.com/archimatetool/archi-modelrepository-plugin/wiki/Setup-and-Configuration
3. Import the collaborative model using the following guide: https://github.com/archimatetool/archi-modelrepository-plugin/wiki/Manage-Workspace#import-a-model
> URL of the repository: git@code.europa.eu:simpl/simpl-open/architecture.git
4. Toggle the Branches view: 

![](./img/toggle_branches.png)

5. Make sure to be on the **master** branch (not the main !) or switch to it:

![](./img/master_branch.png)

6. Make changes to the "Simpl-Open" model as you need
7. Commit your changes (local):

![](./img/commit.png)

8. Publish your changes (to the remote):

![](./img/publish.png)

9. Solve conflicts if any using the wizard