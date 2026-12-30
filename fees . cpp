#include <iostream>

double discount(int pages, double total) {
    if (pages >= 100) return total * 0.10;
    return 0;
}

double bill(int pages) {
    double total = pages * 5.0;
    return total - discount(pages, total);
}

int main() {
    std::cout << bill(99) << " " << bill(100);
}
