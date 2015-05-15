Git Hooks ermöglichen es Scripte lokal auszuführen, je nachdem wo man im Workflow ist. Wir wollen uncrustify immer dann ausführen, wenn man `git commit` ausführt. Dabei schaut sich uncrustify nur die Dateien an die committed werden. Den Hook kann für jedes Repository einzeln einrichten.

Uncrustify nach /usr/bin installieren (braucht Version 0.61)

    cd /tmp
    git clone -b uncrustify-0.61 git@github.com:bengardner/uncrustify.git
    cd uncrustify
    ./configure && make
    sudo mv src/uncrustify /usr/bin

In das git-Repository wechseln, in dem der hook aktiv sein soll:

    // or whatever your path is
    cd ~/projects/PdF/proto2/
    cd .git/hooks
    wget https://raw.githubusercontent.com/githubbrowser/Pre-commit-hooks/master/pre-commit-uncrustify
    wget https://raw.githubusercontent.com/githubbrowser/Pre-commit-hooks/master/canonicalize_filename.sh
    rm pre-commit.sample
    mv pre-commit-uncrustify pre-commit
    chmod +x pre-commit
    chmod +x canonicalize_filename.sh

pre-commit bearbeiten:

    // or whatever your path is
    CONFIG="~/projects/PdF/c7a/misc/uncrustify.cfg"
    SOURCE_LANGUAGE="CPP"
    DELETE_OLD_PATCHES=true

Immer wenn man mit `git add` eine Datei in die stage hinzufügt und dann ein `git commit` ausführt, wird uf der Datei uncrustify aufgerufen. Falls es etwas zu bemängeln gab wird ein patch erzeugt den man nwenden kann um die Probleme zu beheben. Ein Beispiel-Workflow wäre:

    tobi@x230 ~/projects/PdF/proto2 ±master⚡ » git add test.cpp 
    tobi@x230 ~/projects/PdF/proto2 ±master⚡ » git commit
    Parsing: test.cpp as language CPP
    
    The following differences were found between the code to commit and the uncrustify rules:
    
    --- "a/test.cpp"        2015-02-11 14:00:35.512002332 +0100
    +++ "b/test.cpp"        2015-02-11 14:00:41.096004010 +0100
    @@ -1,3 +1,4 @@
    -int main() {
    - int example;
    +int main()
    +{
    +       int example;
     }

You can apply these changes with:

     git apply /tmp/pre-commit-uncrustify-1423659641.patch
    (may need to be called from the root directory of your repository)
    Aborting commit. Apply changes and commit again or skip checking with --no-verify (not recommended).
    tobi@x230 ~/projects/PdF/proto2 ±master⚡ »        
    tobi@x230 ~/projects/PdF/proto2 ±master⚡ » git apply /tmp/pre-commit-uncrustify-1423659641.patch
    tobi@x230 ~/projects/PdF/proto2 ±master⚡ » git commit