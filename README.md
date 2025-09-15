![Header](./github-header-banner.png)
```c++
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class SoftwareEngineer {
public:
    string name, role;
    vector<string> languagesSpoken;

    SoftwareEngineer(const string& n, const string& r, const vector<string>& lang)
        : name(n), role(r), languagesSpoken(lang) {}

    void sayHi() const {
        cout << "Hi, I am " << name << ". " << role << "\n";
    }
};

int main() {
    SoftwareEngineer david("David Vaquero Duran", "Curious Engineer", {"es_ES", "en_UK", "fr_FR"});

    david.sayHi();

    return 0;
}
```
