#include <algorithm>
#include <array>
#include <cctype>
#include <cstdio>
#include <cstddef>
#include <fstream>
#include <iostream>
#include <limits>
#include <memory>
#include <optional>
#include <queue>
#include <sstream>
#include <stack>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <utility>
#include <vector>

struct Book {
    int id{};
    std::string title;
    std::string author;
    std::string topic;
};

// ---------------- CSV & JSON YARDIMCILARI ----------------
namespace Storage {

constexpr const char* kDefaultCsv = "books.csv";
constexpr const char* kDefaultJson = "books.json";

std::string escapeCsv(const std::string& s) {
    bool needsQuotes = false;
    for (char c : s) {
        if (c == ',' || c == '"' || c == '\n' || c == '\r') {
            needsQuotes = true;
            break;
        }
    }
    if (!needsQuotes) return s;

    std::string out = "\"";
    for (char c : s) {
        if (c == '"') out += "\"\"";
        else out += c;
    }
    out += '"';
    return out;
}

bool parseCsvLine(const std::string& line, std::vector<std::string>& cols) {
    cols.clear();
    std::string cur;
    bool inQuotes = false;

    for (std::size_t i = 0; i < line.size(); ++i) {
        const char c = line[i];
        if (inQuotes) {
            if (c == '"') {
                if (i + 1 < line.size() && line[i + 1] == '"') {
                    cur += '"';
                    ++i;
                } else {
                    inQuotes = false;
                }
            } else {
                cur += c;
            }
        } else {
            if (c == '"') {
                inQuotes = true;
            } else if (c == ',') {
                cols.push_back(cur);
                cur.clear();
            } else if (c == '\r') {
                // ignore CR
            } else {
                cur += c;
            }
        }
    }
    cols.push_back(cur);
    return !inQuotes;
}

bool saveCsv(const std::string& path, const std::vector<Book>& books) {
    std::ofstream out(path, std::ios::binary | std::ios::trunc);
    if (!out.is_open()) return false;

    out << "id,title,author,topic\n";
    for (const auto& b : books) {
        out << b.id << ','
            << escapeCsv(b.title) << ','
            << escapeCsv(b.author) << ','
            << escapeCsv(b.topic) << '\n';
    }
    return out.good();
}

bool loadCsv(const std::string& path, std::vector<Book>& books) {
    std::ifstream in(path, std::ios::binary);
    if (!in.is_open()) return false;

    std::vector<Book> loaded;
    std::string line;
    bool firstLine = true;

    while (std::getline(in, line)) {
        if (line.empty()) continue;
        std::vector<std::string> cols;
        if (!parseCsvLine(line, cols)) continue;

        if (firstLine) {
            firstLine = false;
            if (!cols.empty() && cols[0] == "id") continue;
        }
        if (cols.size() < 4) continue;

        Book b{};
        try {
            b.id = std::stoi(cols[0]);
        } catch (...) {
            continue;
        }
        b.title = cols[1];
        b.author = cols[2];
        b.topic = cols[3];
        loaded.push_back(b);
    }

    books = std::move(loaded);
    return true;
}

std::string escapeJson(const std::string& s) {
    std::string out;
    out.reserve(s.size() + 8);
    for (unsigned char c : s) {
        switch (c) {
            case '"':  out += "\\\""; break;
            case '\\': out += "\\\\"; break;
            case '\n': out += "\\n"; break;
            case '\r': out += "\\r"; break;
            case '\t': out += "\\t"; break;
            default:
                if (c < 0x20) {
                    char buf[8];
                    std::snprintf(buf, sizeof(buf), "\\u%04x", c);
                    out += buf;
                } else {
                    out.push_back(static_cast<char>(c));
                }
                break;
        }
    }
    return out;
}

bool saveJson(const std::string& path, const std::vector<Book>& books) {
    std::ofstream out(path, std::ios::binary | std::ios::trunc);
    if (!out.is_open()) return false;

    out << "{\n  \"books\": [\n";
    for (std::size_t i = 0; i < books.size(); ++i) {
        const auto& b = books[i];
        out << "    {\n"
            << "      \"id\": " << b.id << ",\n"
            << "      \"title\": \"" << escapeJson(b.title) << "\",\n"
            << "      \"author\": \"" << escapeJson(b.author) << "\",\n"
            << "      \"topic\": \"" << escapeJson(b.topic) << "\"\n"
            << "    }" << (i + 1 < books.size() ? "," : "") << "\n";
    }
    out << "  ]\n}\n";
    return out.good();
}

std::string unescapeJsonString(const std::string& raw) {
    std::string out;
    out.reserve(raw.size());
    for (std::size_t i = 0; i < raw.size(); ++i) {
        if (raw[i] == '\\' && i + 1 < raw.size()) {
            const char esc = raw[++i];
            if (esc == '"') out.push_back('"');
            else if (esc == '\\') out.push_back('\\');
            else if (esc == 'n') out.push_back('\n');
            else if (esc == 'r') out.push_back('\r');
            else if (esc == 't') out.push_back('\t');
            else out.push_back(esc);
        } else {
            out.push_back(raw[i]);
        }
    }
    return out;
}

std::optional<std::string> extractJsonString(const std::string& obj, const std::string& key) {
    const std::string pattern = "\"" + key + "\"";
    auto kpos = obj.find(pattern);
    if (kpos == std::string::npos) return std::nullopt;
    auto colon = obj.find(':', kpos + pattern.size());
    if (colon == std::string::npos) return std::nullopt;
    auto q1 = obj.find('"', colon + 1);
    if (q1 == std::string::npos) return std::nullopt;

    std::size_t i = q1 + 1;
    std::string raw;
    while (i < obj.size()) {
        if (obj[i] == '\\' && i + 1 < obj.size()) {
            raw.push_back(obj[i]);
            raw.push_back(obj[i + 1]);
            i += 2;
        } else if (obj[i] == '"') {
            return unescapeJsonString(raw);
        } else {
            raw.push_back(obj[i]);
            ++i;
        }
    }
    return std::nullopt;
}

std::optional<int> extractJsonInt(const std::string& obj, const std::string& key) {
    const std::string pattern = "\"" + key + "\"";
    auto kpos = obj.find(pattern);
    if (kpos == std::string::npos) return std::nullopt;
    auto colon = obj.find(':', kpos + pattern.size());
    if (colon == std::string::npos) return std::nullopt;

    std::size_t i = colon + 1;
    while (i < obj.size() && std::isspace(static_cast<unsigned char>(obj[i]))) ++i;
    std::size_t start = i;
    if (i < obj.size() && (obj[i] == '-' || obj[i] == '+')) ++i;
    while (i < obj.size() && std::isdigit(static_cast<unsigned char>(obj[i]))) ++i;
    if (start == i) return std::nullopt;

    try {
        return std::stoi(obj.substr(start, i - start));
    } catch (...) {
        return std::nullopt;
    }
}

bool loadJson(const std::string& path, std::vector<Book>& books) {
    std::ifstream in(path, std::ios::binary);
    if (!in.is_open()) return false;

    std::ostringstream ss;
    ss << in.rdbuf();
    const std::string content = ss.str();

    std::vector<Book> loaded;
    std::size_t pos = 0;
    while (true) {
        auto openBrace = content.find('{', pos);
        if (openBrace == std::string::npos) break;
        auto closeBrace = content.find('}', openBrace + 1);
        if (closeBrace == std::string::npos) break;

        const std::string obj = content.substr(openBrace, closeBrace - openBrace + 1);
        auto idOpt = extractJsonInt(obj, "id");
        auto titleOpt = extractJsonString(obj, "title");
        auto authorOpt = extractJsonString(obj, "author");
        auto topicOpt = extractJsonString(obj, "topic");

        if (idOpt && titleOpt && authorOpt && topicOpt) {
            loaded.push_back(Book{*idOpt, *titleOpt, *authorOpt, *topicOpt});
        }
        pos = closeBrace + 1;
    }

    books = std::move(loaded);
    return true;
}

} // namespace Storage

// ---------------- SORTING & BINARY SEARCH ----------------
namespace Algorithms {

std::string toLower(const std::string& s) {
    std::string out;
    out.reserve(s.size());
    for (unsigned char c : s) {
        out.push_back(static_cast<char>(std::tolower(c)));
    }
    return out;
}

bool lessByField(const Book& a, const Book& b, int field) {
    if (field == 1) return toLower(a.title) < toLower(b.title);
    if (field == 2) return toLower(a.author) < toLower(b.author);
    if (field == 3) return toLower(a.topic) < toLower(b.topic);
    return a.id < b.id;
}

std::size_t partitionQuick(std::vector<Book>& arr, std::size_t low, std::size_t high, int field) {
    const Book pivot = arr[high];
    std::size_t i = low;
    for (std::size_t j = low; j < high; ++j) {
        if (lessByField(arr[j], pivot, field)) {
            std::swap(arr[i], arr[j]);
            ++i;
        }
    }
    std::swap(arr[i], arr[high]);
    return i;
}

void quickSortRec(std::vector<Book>& arr, std::size_t low, std::size_t high, int field) {
    if (low >= high) return;
    const std::size_t pi = partitionQuick(arr, low, high, field);
    if (pi > low) quickSortRec(arr, low, pi - 1, field);
    quickSortRec(arr, pi + 1, high, field);
}

void quickSort(std::vector<Book>& arr, int field) {
    if (arr.size() < 2) return;
    quickSortRec(arr, 0, arr.size() - 1, field);
}

void mergeParts(std::vector<Book>& arr, std::size_t left, std::size_t mid, std::size_t right, int field) {
    std::vector<Book> temp;
    temp.reserve(right - left + 1);

    std::size_t i = left;
    std::size_t j = mid + 1;

    while (i <= mid && j <= right) {
        if (!lessByField(arr[j], arr[i], field)) {
            temp.push_back(arr[i++]);
        } else {
            temp.push_back(arr[j++]);
        }
    }
    while (i <= mid) temp.push_back(arr[i++]);
    while (j <= right) temp.push_back(arr[j++]);

    for (std::size_t k = 0; k < temp.size(); ++k) {
        arr[left + k] = std::move(temp[k]);
    }
}

void mergeSortRec(std::vector<Book>& arr, std::size_t left, std::size_t right, int field) {
    if (left >= right) return;
    const std::size_t mid = left + (right - left) / 2;
    mergeSortRec(arr, left, mid, field);
    mergeSortRec(arr, mid + 1, right, field);
    mergeParts(arr, left, mid, right, field);
}

void mergeSort(std::vector<Book>& arr, int field) {
    if (arr.size() < 2) return;
    mergeSortRec(arr, 0, arr.size() - 1, field);
}

std::optional<Book> binarySearchById(const std::vector<Book>& sortedById, int targetId) {
    if (sortedById.empty()) return std::nullopt;
    std::size_t low = 0;
    std::size_t high = sortedById.size() - 1;

    while (low <= high) {
        const std::size_t mid = low + (high - low) / 2;
        if (sortedById[mid].id == targetId) return sortedById[mid];
        if (sortedById[mid].id < targetId) low = mid + 1;
        else {
            if (mid == 0) break;
            high = mid - 1;
        }
    }
    return std::nullopt;
}

} // namespace Algorithms

// ---------------- RAF ROTASI (BFS / DIJKSTRA) ----------------
class ShelfGraph {
public:
    struct Edge {
        std::string to;
        int weight{};
    };

    struct RouteResult {
        bool found{false};
        int totalWeight{0};
        int hops{0};
        std::vector<std::string> path;
        std::string algorithm;
    };

private:
    std::vector<std::string> nodes_;
    std::unordered_map<std::string, std::vector<Edge>> adj_;

    static std::string toUpper(const std::string& s) {
        std::string out = s;
        for (char& c : out) {
            c = static_cast<char>(std::toupper(static_cast<unsigned char>(c)));
        }
        return out;
    }

public:
    ShelfGraph() { resetDefault(); }

    void resetDefault() {
        nodes_ = {"GIRIS", "A1", "A2", "B1", "B2", "C1", "MASA"};
        adj_.clear();

        auto addUndirected = [&](const std::string& u, const std::string& v, int w) {
            adj_[u].push_back({v, w});
            adj_[v].push_back({u, w});
        };

        addUndirected("GIRIS", "A1", 2);
        addUndirected("GIRIS", "B1", 5);
        addUndirected("A1", "A2", 2);
        addUndirected("A1", "B1", 3);
        addUndirected("A2", "C1", 4);
        addUndirected("B1", "B2", 2);
        addUndirected("B1", "C1", 6);
        addUndirected("B2", "C1", 2);
        addUndirected("C1", "MASA", 3);
        addUndirected("A2", "MASA", 9);
    }

    bool hasNode(const std::string& name) const {
        return adj_.find(toUpper(name)) != adj_.end();
    }

    std::string nodeListText() const {
        std::string out;
        for (std::size_t i = 0; i < nodes_.size(); ++i) {
            out += nodes_[i];
            if (i + 1 < nodes_.size()) out += ", ";
        }
        return out;
    }

    RouteResult bfs(const std::string& startRaw, const std::string& goalRaw) const {
        const std::string start = toUpper(startRaw);
        const std::string goal = toUpper(goalRaw);
        RouteResult res;
        res.algorithm = "BFS";

        if (!hasNode(start) || !hasNode(goal)) return res;

        std::queue<std::string> q;
        std::unordered_set<std::string> visited;
        std::unordered_map<std::string, std::string> parent;

        q.push(start);
        visited.insert(start);

        while (!q.empty()) {
            const std::string cur = q.front();
            q.pop();
            if (cur == goal) {
                res.found = true;
                break;
            }
            for (const auto& edge : adj_.at(cur)) {
                if (visited.insert(edge.to).second) {
                    parent[edge.to] = cur;
                    q.push(edge.to);
                }
            }
        }

        if (!res.found) return res;

        for (std::string cur = goal; ; cur = parent[cur]) {
            res.path.push_back(cur);
            if (cur == start) break;
        }
        std::reverse(res.path.begin(), res.path.end());
        res.hops = static_cast<int>(res.path.size()) - 1;

        for (std::size_t i = 0; i + 1 < res.path.size(); ++i) {
            for (const auto& e : adj_.at(res.path[i])) {
                if (e.to == res.path[i + 1]) {
                    res.totalWeight += e.weight;
                    break;
                }
            }
        }
        return res;
    }

    RouteResult dijkstra(const std::string& startRaw, const std::string& goalRaw) const {
        const std::string start = toUpper(startRaw);
        const std::string goal = toUpper(goalRaw);
        RouteResult res;
        res.algorithm = "Dijkstra";

        if (!hasNode(start) || !hasNode(goal)) return res;

        const int INF = std::numeric_limits<int>::max() / 4;
        std::unordered_map<std::string, int> dist;
        std::unordered_map<std::string, std::string> parent;
        for (const auto& n : nodes_) dist[n] = INF;

        using State = std::pair<int, std::string>;
        std::priority_queue<State, std::vector<State>, std::greater<State>> pq;

        dist[start] = 0;
        pq.push({0, start});

        while (!pq.empty()) {
            const auto [d, cur] = pq.top();
            pq.pop();
            if (d > dist[cur]) continue;
            if (cur == goal) break;

            for (const auto& edge : adj_.at(cur)) {
                const int nd = d + edge.weight;
                if (nd < dist[edge.to]) {
                    dist[edge.to] = nd;
                    parent[edge.to] = cur;
                    pq.push({nd, edge.to});
                }
            }
        }

        if (dist[goal] >= INF) return res;

        res.found = true;
        res.totalWeight = dist[goal];
        for (std::string cur = goal; ; cur = parent[cur]) {
            res.path.push_back(cur);
            if (cur == start) break;
        }
        std::reverse(res.path.begin(), res.path.end());
        res.hops = static_cast<int>(res.path.size()) - 1;
        return res;
    }

    void printGraphMap(const std::optional<RouteResult>& selected) const {
        std::unordered_set<std::string> activeNodes;
        std::unordered_set<std::string> activeEdges;

        if (selected && selected->found && selected->path.size() >= 2) {
            for (const auto& n : selected->path) activeNodes.insert(n);
            for (std::size_t i = 0; i + 1 < selected->path.size(); ++i) {
                const std::string& a = selected->path[i];
                const std::string& b = selected->path[i + 1];
                activeEdges.insert(a + "->" + b);
                activeEdges.insert(b + "->" + a);
            }
        }

        auto mark = [&](const std::string& n) {
            return activeNodes.count(n) ? "*" + n + "*" : n;
        };

        std::cout << "\n--- RAF GRAFIGI (Text-Based Harita, * = Secili Rota) ---\n";
        std::cout << "  " << mark("GIRIS") << " --(2)-- " << mark("A1") << " --(2)-- " << mark("A2") << " --(9)-- " << mark("MASA") << "\n";
        std::cout << "    | \\       |         |\n";
        std::cout << "   (5) (3)     (4)       (3)\n";
        std::cout << "    |     \\   |         |\n";
        std::cout << "  " << mark("B1") << " --(2)-- " << mark("B2") << " --(2)-- " << mark("C1") << "\n\n";

        std::cout << "Komsuluk ve Agirliklar:\n";
        for (const auto& u : nodes_) {
            std::cout << "  " << (activeNodes.count(u) ? "* " : "  ") << u << " -> ";
            const auto& edges = adj_.at(u);
            for (std::size_t i = 0; i < edges.size(); ++i) {
                const bool onRoute = activeEdges.count(u + "->" + edges[i].to) > 0;
                std::cout << (onRoute ? "*" : "")
                          << edges[i].to << "(w:" << edges[i].weight << ")"
                          << (onRoute ? "*" : "");
                if (i + 1 < edges.size()) std::cout << ", ";
            }
            std::cout << "\n";
        }
    }
};

// ---------------- TRIE (Onek Arama) ----------------
class Trie {
private:
    struct Node {
        std::array<std::unique_ptr<Node>, 256> next{};
        std::vector<int> bookIds;
    };

    std::unique_ptr<Node> root_ = std::make_unique<Node>();

    static std::string toLower(const std::string& s) {
        std::string out;
        out.reserve(s.size());
        for (unsigned char c : s) {
            out.push_back(static_cast<char>(std::tolower(c)));
        }
        return out;
    }

    static void addUnique(std::vector<int>& vec, int id) {
        if (std::find(vec.begin(), vec.end(), id) == vec.end()) {
            vec.push_back(id);
        }
    }

    static void removeVal(std::vector<int>& vec, int id) {
        vec.erase(std::remove(vec.begin(), vec.end(), id), vec.end());
    }

public:
    void clear() { root_ = std::make_unique<Node>(); }

    void insert(const std::string& key, int bookId) {
        const std::string norm = toLower(key);
        if (norm.empty()) return;

        Node* cur = root_.get();
        for (unsigned char c : norm) {
            if (!cur->next[c]) cur->next[c] = std::make_unique<Node>();
            cur = cur->next[c].get();
            addUnique(cur->bookIds, bookId);
        }
    }

    void remove(const std::string& key, int bookId) {
        const std::string norm = toLower(key);
        Node* cur = root_.get();
        for (unsigned char c : norm) {
            if (!cur->next[c]) return;
            cur = cur->next[c].get();
            removeVal(cur->bookIds, bookId);
        }
    }

    std::vector<int> searchPrefix(const std::string& prefix) const {
        const std::string norm = toLower(prefix);
        if (norm.empty()) return {};

        const Node* cur = root_.get();
        for (unsigned char c : norm) {
            if (!cur->next[c]) return {};
            cur = cur->next[c].get();
        }
        return cur->bookIds;
    }
};

// ---------------- AVL TREE (ID -> vector index) ----------------
class AvlTree {
private:
    struct Node {
        int id{};
        std::size_t index{};
        int height{1};
        std::unique_ptr<Node> left;
        std::unique_ptr<Node> right;
    };

    std::unique_ptr<Node> root_;

    static int h(const Node* n) { return n ? n->height : 0; }
    static int bf(const Node* n) { return n ? h(n->left.get()) - h(n->right.get()) : 0; }

    static void updateH(Node* n) {
        if (n) n->height = 1 + std::max(h(n->left.get()), h(n->right.get()));
    }

    static std::unique_ptr<Node> rotateRight(std::unique_ptr<Node> y) {
        auto x = std::move(y->left);
        auto t2 = std::move(x->right);
        x->right = std::move(y);
        x->right->left = std::move(t2);
        updateH(x->right.get());
        updateH(x.get());
        return x;
    }

    static std::unique_ptr<Node> rotateLeft(std::unique_ptr<Node> x) {
        auto y = std::move(x->right);
        auto t2 = std::move(y->left);
        y->left = std::move(x);
        y->left->right = std::move(t2);
        updateH(y->left.get());
        updateH(y.get());
        return y;
    }

    static std::unique_ptr<Node> insertRec(std::unique_ptr<Node> n, int id, std::size_t idx) {
        if (!n) {
            auto node = std::make_unique<Node>();
            node->id = id;
            node->index = idx;
            return node;
        }
        if (id < n->id) n->left = insertRec(std::move(n->left), id, idx);
        else if (id > n->id) n->right = insertRec(std::move(n->right), id, idx);
        else { n->index = idx; return n; }

        updateH(n.get());
        const int balance = bf(n.get());

        if (balance > 1 && id < n->left->id) return rotateRight(std::move(n));
        if (balance < -1 && id > n->right->id) return rotateLeft(std::move(n));
        if (balance > 1 && id > n->left->id) {
            n->left = rotateLeft(std::move(n->left));
            return rotateRight(std::move(n));
        }
        if (balance < -1 && id < n->right->id) {
            n->right = rotateRight(std::move(n->right));
            return rotateLeft(std::move(n));
        }
        return n;
    }

    static Node* minNode(Node* n) {
        while (n && n->left) n = n->left.get();
        return n;
    }

    static std::unique_ptr<Node> eraseRec(std::unique_ptr<Node> n, int id) {
        if (!n) return nullptr;
        if (id < n->id) n->left = eraseRec(std::move(n->left), id);
        else if (id > n->id) n->right = eraseRec(std::move(n->right), id);
        else {
            if (!n->left || !n->right) {
                n = n->left ? std::move(n->left) : std::move(n->right);
            } else {
                Node* succ = minNode(n->right.get());
                n->id = succ->id;
                n->index = succ->index;
                n->right = eraseRec(std::move(n->right), succ->id);
            }
        }
        if (!n) return nullptr;

        updateH(n.get());
        const int balance = bf(n.get());

        if (balance > 1 && bf(n->left.get()) >= 0) return rotateRight(std::move(n));
        if (balance > 1 && bf(n->left.get()) < 0) {
            n->left = rotateLeft(std::move(n->left));
            return rotateRight(std::move(n));
        }
        if (balance < -1 && bf(n->right.get()) <= 0) return rotateLeft(std::move(n));
        if (balance < -1 && bf(n->right.get()) > 0) {
            n->right = rotateRight(std::move(n->right));
            return rotateLeft(std::move(n));
        }
        return n;
    }

    static void collectInOrder(const Node* n, std::vector<std::pair<int, int>>& out) {
        if (!n) return;
        collectInOrder(n->left.get(), out);
        out.emplace_back(n->id, bf(n));
        collectInOrder(n->right.get(), out);
    }

    void printTreeRec(const Node* n,
                      const std::vector<Book>& books,
                      const std::string& prefix,
                      bool isLast,
                      const std::string& role) const {
        if (!n) return;

        std::cout << prefix << (isLast ? "â””â”€â”€ " : "â”œâ”€â”€ ");
        std::cout << role << " [ID:" << n->id
                  << " h:" << n->height
                  << " BF:" << bf(n) << "]";
        if (n->index < books.size()) {
            std::cout << " " << books[n->index].title;
        }
        std::cout << "\n";

        const std::string childPrefix = prefix + (isLast ? "    " : "â”‚   ");
        const bool hasLeft = (n->left != nullptr);
        const bool hasRight = (n->right != nullptr);

        if (hasLeft && hasRight) {
            printTreeRec(n->left.get(), books, childPrefix, false, "L");
            printTreeRec(n->right.get(), books, childPrefix, true, "R");
        } else if (hasLeft) {
            printTreeRec(n->left.get(), books, childPrefix, true, "L");
        } else if (hasRight) {
            printTreeRec(n->right.get(), books, childPrefix, true, "R");
        }
    }

public:
    void clear() { root_.reset(); }
    void insert(int id, std::size_t idx) { root_ = insertRec(std::move(root_), id, idx); }
    void erase(int id) { root_ = eraseRec(std::move(root_), id); }

    std::optional<std::size_t> findIndex(int id) const {
        const Node* cur = root_.get();
        while (cur) {
            if (id < cur->id) cur = cur->left.get();
            else if (id > cur->id) cur = cur->right.get();
            else return cur->index;
        }
        return std::nullopt;
    }

    int height() const { return h(root_.get()); }

    std::vector<std::pair<int, int>> inOrderBalance() const {
        std::vector<std::pair<int, int>> out;
        collectInOrder(root_.get(), out);
        return out;
    }

    void printTreeVisual(const std::vector<Book>& books) const {
        if (!root_) {
            std::cout << "  (AVL agaci bos)\n";
            return;
        }
        std::cout << "AVL Agaci (Kok -> Yaprak)\n";
        printTreeRec(root_.get(), books, "", true, "ROOT");
    }

    void printLevelOrderWithBooks(const std::vector<Book>& books) const {
        if (!root_) {
            std::cout << "  (AVL agaci bos)\n";
            return;
        }

        std::queue<const Node*> q;
        q.push(root_.get());
        int level = 0;

        while (!q.empty()) {
            const std::size_t count = q.size();
            std::cout << "  Seviye " << level << ":\n";

            for (std::size_t i = 0; i < count; ++i) {
                const Node* cur = q.front();
                q.pop();

                const std::string leftStr = cur->left ? std::to_string(cur->left->id) : "-";
                const std::string rightStr = cur->right ? std::to_string(cur->right->id) : "-";

                std::string info = "(kayit bulunamadi)";
                if (cur->index < books.size()) {
                    const Book& b = books[cur->index];
                    info = b.title + " | " + b.author + " | " + b.topic;
                }

                std::cout << "    [" << cur->id
                          << " h:" << cur->height
                          << " BF:" << bf(cur)
                          << " L:" << leftStr
                          << " R:" << rightStr << "]"
                          << " -> " << info << "\n";

                if (cur->left) q.push(cur->left.get());
                if (cur->right) q.push(cur->right.get());
            }
            ++level;
        }
    }
};

// ---------------- LIBRARY ----------------
class Library {
private:
    enum class ActionType {
        Add,
        Update,
        Delete
    };

    struct UndoAction {
        ActionType type{};
        Book before{};
        Book after{};
    };

    std::vector<Book> books_;
    int nextId_ = 1;

    std::stack<UndoAction> undoStack_;
    std::stack<UndoAction> redoStack_;

    AvlTree avlIdIndex_;
    Trie titleTrie_;
    Trie authorTrie_;
    Trie topicTrie_;
    ShelfGraph shelfGraph_;

    void clearRedoStack() {
        while (!redoStack_.empty()) redoStack_.pop();
    }

    void clearUndoHistory() {
        while (!undoStack_.empty()) undoStack_.pop();
        clearRedoStack();
    }

    void recordUndo(const UndoAction& action) {
        undoStack_.push(action);
        clearRedoStack();
    }

    static void flushLine() {
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    }

    static std::string trim(const std::string& s) {
        std::size_t start = 0;
        while (start < s.size() && std::isspace(static_cast<unsigned char>(s[start]))) ++start;
        std::size_t end = s.size();
        while (end > start && std::isspace(static_cast<unsigned char>(s[end - 1]))) --end;
        return s.substr(start, end - start);
    }

    static std::string readLine(const std::string& prompt) {
        std::cout << prompt;
        std::string line;
        std::getline(std::cin, line);
        return trim(line);
    }

    static bool readInt(const std::string& prompt, int& out) {
        std::cout << prompt;
        if (!(std::cin >> out)) {
            std::cin.clear();
            flushLine();
            std::cout << "Gecersiz sayi.\n";
            return false;
        }
        flushLine();
        return true;
    }

    static void printBook(const Book& b) {
        std::cout << "  [" << b.id << "] " << b.title
                  << " | Yazar: " << b.author
                  << " | Konu: " << b.topic << "\n";
    }

    void syncNextId() {
        int maxId = 0;
        for (const auto& b : books_) {
            if (b.id > maxId) maxId = b.id;
        }
        nextId_ = maxId + 1;
    }

    void rebuildAllIndexes() {
        avlIdIndex_.clear();
        titleTrie_.clear();
        authorTrie_.clear();
        topicTrie_.clear();

        for (std::size_t i = 0; i < books_.size(); ++i) {
            const Book& b = books_[i];
            avlIdIndex_.insert(b.id, i);
            titleTrie_.insert(b.title, b.id);
            authorTrie_.insert(b.author, b.id);
            topicTrie_.insert(b.topic, b.id);
        }
        syncNextId();
    }

    std::vector<Book> booksFromIds(const std::vector<int>& ids) const {
        std::vector<Book> result;
        for (int id : ids) {
            auto idx = avlIdIndex_.findIndex(id);
            if (idx.has_value() && *idx < books_.size()) {
                result.push_back(books_[*idx]);
            }
        }
        return result;
    }

    void quickSortPreview() const {
        std::cout << "Alan [1] Ad  [2] Yazar  [3] Konu  [4] ID: ";
        std::string f = readLine("");
        int field = 1;
        if (f == "2") field = 2;
        else if (f == "3") field = 3;
        else if (f == "4") field = 4;

        std::vector<Book> copy = books_;
        Algorithms::quickSort(copy, field);
        printList(copy, "QUICKSORT ONIZLEME");
        readLine("Devam etmek icin Enter'a basin...");
    }

    void mergeSortPreview() const {
        std::cout << "Alan [1] Ad  [2] Yazar  [3] Konu  [4] ID: ";
        std::string f = readLine("");
        int field = 4;
        if (f == "1") field = 1;
        else if (f == "2") field = 2;
        else if (f == "3") field = 3;

        std::vector<Book> copy = books_;
        Algorithms::mergeSort(copy, field);
        printList(copy, "MERGESORT ONIZLEME");
        readLine("Devam etmek icin Enter'a basin...");
    }

    void binarySearchPreview() const {
        int id{};
        if (!readInt("Binary Search ID: ", id)) return;

        std::vector<Book> sortedById = books_;
        Algorithms::mergeSort(sortedById, 4);
        auto found = Algorithms::binarySearchById(sortedById, id);

        std::vector<Book> res;
        if (found.has_value()) res.push_back(*found);
        printList(res, "BINARY SEARCH ID: " + std::to_string(id));
        readLine("Devam etmek icin Enter'a basin...");
    }

public:
    Library() {
        if (Storage::loadJson(Storage::kDefaultJson, books_)) {
            rebuildAllIndexes();
            std::cout << "[Bilgi] " << Storage::kDefaultJson << " yuklendi (" << books_.size() << " kitap).\n";
            return;
        }
        if (Storage::loadCsv(Storage::kDefaultCsv, books_)) {
            rebuildAllIndexes();
            std::cout << "[Bilgi] " << Storage::kDefaultCsv << " yuklendi (" << books_.size() << " kitap).\n";
            return;
        }

        books_ = {
            {1, "Clean Code", "Robert C. Martin", "Yazilim"},
            {2, "Algoritmalara Giris", "Cormen", "Algoritma"}
        };
        rebuildAllIndexes();
    }

    void saveBothAuto() const {
        const bool csvOk = Storage::saveCsv(Storage::kDefaultCsv, books_);
        const bool jsonOk = Storage::saveJson(Storage::kDefaultJson, books_);
        std::cout << "[Kayit] CSV: " << (csvOk ? "OK" : "HATA")
                  << " | JSON: " << (jsonOk ? "OK" : "HATA") << "\n";
    }

    void saveCsvAction() const {
        const std::string path = readLine("CSV dosya adi (bos=books.csv): ");
        const std::string target = path.empty() ? Storage::kDefaultCsv : path;
        if (Storage::saveCsv(target, books_)) {
            std::cout << ">> CSV kaydedildi: " << target << "\n";
        } else {
            std::cout << ">> CSV kaydedilemedi: " << target << "\n";
        }
    }

    void saveJsonAction() const {
        const std::string path = readLine("JSON dosya adi (bos=books.json): ");
        const std::string target = path.empty() ? Storage::kDefaultJson : path;
        if (Storage::saveJson(target, books_)) {
            std::cout << ">> JSON kaydedildi: " << target << "\n";
        } else {
            std::cout << ">> JSON kaydedilemedi: " << target << "\n";
        }
    }

    void loadAction() {
        const std::string mode = readLine("Yukle [1] CSV  [2] JSON: ");
        if (mode == "1") {
            const std::string path = readLine("CSV dosya adi (bos=books.csv): ");
            const std::string target = path.empty() ? Storage::kDefaultCsv : path;
            if (Storage::loadCsv(target, books_)) {
                rebuildAllIndexes();
                clearUndoHistory();
                std::cout << ">> CSV yuklendi: " << target << "\n";
            } else {
                std::cout << ">> CSV okunamadi: " << target << "\n";
            }
        } else if (mode == "2") {
            const std::string path = readLine("JSON dosya adi (bos=books.json): ");
            const std::string target = path.empty() ? Storage::kDefaultJson : path;
            if (Storage::loadJson(target, books_)) {
                rebuildAllIndexes();
                clearUndoHistory();
                std::cout << ">> JSON yuklendi: " << target << "\n";
            } else {
                std::cout << ">> JSON okunamadi: " << target << "\n";
            }
        } else {
            std::cout << "Gecersiz secim.\n";
        }
    }

    void printList(const std::vector<Book>& list, const std::string& header) const {
        std::cout << "\n================ " << header << " (" << list.size() << ") ================\n";
        if (list.empty()) {
            std::cout << "  Kayit bulunamadi.\n";
        } else {
            for (const auto& b : list) printBook(b);
        }
        std::cout << "AVL Yukseklik: " << avlIdIndex_.height()
                  << " | Undo: " << undoStack_.size()
                  << " | Redo: " << redoStack_.size() << "\n";
        std::cout << "==============================================================\n";
    }

    void addBook() {
        Book b;
        b.id = nextId_++;
        b.title = readLine("Kitap adi: ");
        b.author = readLine("Yazar: ");
        b.topic = readLine("Konu: ");

        if (b.title.empty() || b.author.empty() || b.topic.empty()) {
            --nextId_;
            std::cout << "Bos alan birakilamaz; ekleme iptal edildi.\n";
            return;
        }

        const std::size_t idx = books_.size();
        books_.push_back(b);

        avlIdIndex_.insert(b.id, idx);
        titleTrie_.insert(b.title, b.id);
        authorTrie_.insert(b.author, b.id);
        topicTrie_.insert(b.topic, b.id);

        recordUndo(UndoAction{ActionType::Add, Book{}, b});
        std::cout << ">> Eklendi (ID: " << b.id << ")\n";
    }

    void updateBook() {
        int id{};
        if (!readInt("Guncellenecek ID: ", id)) return;

        auto idx = avlIdIndex_.findIndex(id);
        if (!idx.has_value()) {
            std::cout << "ID bulunamadi (AVL).\n";
            return;
        }

        Book& current = books_[*idx];
        const Book before = current;

        std::cout << "Mevcut -> ";
        printBook(current);

        std::string newTitle = readLine("Yeni kitap adi (bos=ayni): ");
        std::string newAuthor = readLine("Yeni yazar (bos=ayni): ");
        std::string newTopic = readLine("Yeni konu (bos=ayni): ");

        bool changed = false;
        if (!newTitle.empty() && newTitle != current.title) {
            titleTrie_.remove(current.title, current.id);
            current.title = newTitle;
            titleTrie_.insert(current.title, current.id);
            changed = true;
        }
        if (!newAuthor.empty() && newAuthor != current.author) {
            authorTrie_.remove(current.author, current.id);
            current.author = newAuthor;
            authorTrie_.insert(current.author, current.id);
            changed = true;
        }
        if (!newTopic.empty() && newTopic != current.topic) {
            topicTrie_.remove(current.topic, current.id);
            current.topic = newTopic;
            topicTrie_.insert(current.topic, current.id);
            changed = true;
        }

        if (changed) {
            recordUndo(UndoAction{ActionType::Update, before, current});
            std::cout << ">> Guncellendi.\n";
        } else {
            std::cout << ">> Degisiklik yapilmadi.\n";
        }
    }

    void deleteBook() {
        int id{};
        if (!readInt("Silinecek ID: ", id)) return;

        auto idx = avlIdIndex_.findIndex(id);
        if (!idx.has_value()) {
            std::cout << "ID bulunamadi (AVL).\n";
            return;
        }

        const Book removed = books_[*idx];
        books_.erase(books_.begin() + static_cast<std::ptrdiff_t>(*idx));

        rebuildAllIndexes();
        recordUndo(UndoAction{ActionType::Delete, removed, Book{}});
        std::cout << ">> Silindi: [" << removed.id << "] " << removed.title << "\n";
    }

    void undoLast() {
        if (undoStack_.empty()) {
            std::cout << ">> Geri alinacak islem yok (Undo stack bos).\n";
            return;
        }

        const UndoAction action = undoStack_.top();
        undoStack_.pop();

        if (action.type == ActionType::Add) {
            // Eklemeyi geri al -> sil
            auto it = std::find_if(books_.begin(), books_.end(),
                                   [&](const Book& b) { return b.id == action.after.id; });
            if (it != books_.end()) books_.erase(it);
            rebuildAllIndexes();
            std::cout << ">> UNDO (Ekleme geri alindi): [" << action.after.id << "] " << action.after.title << "\n";
        } else if (action.type == ActionType::Delete) {
            // Silmeyi geri al -> eski kaydi ekle
            books_.push_back(action.before);
            rebuildAllIndexes();
            std::cout << ">> UNDO (Silme geri alindi): [" << action.before.id << "] " << action.before.title << "\n";
        } else if (action.type == ActionType::Update) {
            // Guncellemeyi geri al -> eski degerlere don
            auto idx = avlIdIndex_.findIndex(action.before.id);
            if (idx.has_value()) books_[*idx] = action.before;
            rebuildAllIndexes();
            std::cout << ">> UNDO (Guncelleme geri alindi): [" << action.before.id << "] " << action.before.title << "\n";
        }

        redoStack_.push(action);
    }

    void redoLast() {
        if (redoStack_.empty()) {
            std::cout << ">> Ileri alinacak islem yok (Redo stack bos).\n";
            return;
        }

        const UndoAction action = redoStack_.top();
        redoStack_.pop();

        if (action.type == ActionType::Add) {
            // Eklemeyi tekrar uygula
            books_.push_back(action.after);
            rebuildAllIndexes();
            std::cout << ">> REDO (Ekleme tekrar yapildi): [" << action.after.id << "] " << action.after.title << "\n";
        } else if (action.type == ActionType::Delete) {
            // Silmeyi tekrar uygula
            auto it = std::find_if(books_.begin(), books_.end(),
                                   [&](const Book& b) { return b.id == action.before.id; });
            if (it != books_.end()) books_.erase(it);
            rebuildAllIndexes();
            std::cout << ">> REDO (Silme tekrar yapildi): [" << action.before.id << "] " << action.before.title << "\n";
        } else if (action.type == ActionType::Update) {
            // Guncellemeyi tekrar uygula
            auto idx = avlIdIndex_.findIndex(action.after.id);
            if (idx.has_value()) books_[*idx] = action.after;
            rebuildAllIndexes();
            std::cout << ">> REDO (Guncelleme tekrar yapildi): [" << action.after.id << "] " << action.after.title << "\n";
        }

        undoStack_.push(action);
    }

    bool bookScreen() {
        while (true) {
            printList(books_, "KITAP LISTESI");
            std::cout << "Aksiyon: [E] Ekle | [G] Guncelle | [S] Sil | [U] Undo | [R] Redo | [V] AVL | [Q] QuickSort | [M] MergeSort | [B] BinSearch | [C] CSV | [J] JSON | [Y] Yukle | [A] Ana Menu | [0] Cikis\n"
                      << "Secim: ";

            std::string cmd = readLine("");
            if (cmd.empty()) continue;

            const char c = static_cast<char>(std::tolower(static_cast<unsigned char>(cmd[0])));
            if (c == 'e') addBook();
            else if (c == 'g') updateBook();
            else if (c == 's') deleteBook();
            else if (c == 'u') undoLast();
            else if (c == 'r') redoLast();
            else if (c == 'q') quickSortPreview();
            else if (c == 'm') mergeSortPreview();
            else if (c == 'b') binarySearchPreview();
            else if (c == 'c') saveCsvAction();
            else if (c == 'j') saveJsonAction();
            else if (c == 'y') loadAction();
            else if (c == 'v') {
                std::cout << "\n--- AVL AGACI (Gorsel + Seviye + L/R + Kitap) ---\n";
                avlIdIndex_.printTreeVisual(books_);
                std::cout << "\n";
                avlIdIndex_.printLevelOrderWithBooks(books_);
                std::cout << "In-Order (ID, BF): ";
                for (const auto& [id, bf] : avlIdIndex_.inOrderBalance()) {
                    std::cout << "(" << id << ", BF=" << bf << ") ";
                }
                std::cout << "\n";
                readLine("Devam etmek icin Enter'a basin...");
            } else if (c == 'a') return false;
            else if (c == '0') return true;
            else std::cout << "Gecersiz secim.\n";
        }
    }

    bool searchScreen() const {
        std::vector<Book> results = books_;
        std::string header = "TUM KITAPLAR";

        while (true) {
            printList(results, header);
            std::cout << "Arama: [1] Ad (Trie) | [2] ID (AVL) | [3] Yazar (Trie) | [4] Konu (Trie) | [5] ID (BinarySearch) | [T] Tumu | [A] Ana Menu | [0] Cikis\n"
                      << "Secim: ";

            std::string cmd = readLine("");
            if (cmd.empty()) continue;

            const char c = static_cast<char>(std::tolower(static_cast<unsigned char>(cmd[0])));
            if (c == 'a') return false;
            if (c == '0') return true;
            if (c == 't') {
                results = books_;
                header = "TUM KITAPLAR";
            } else if (c == '1') {
                const std::string q = readLine("Ad onek ara: ");
                results = booksFromIds(titleTrie_.searchPrefix(q));
                header = "TRIE AD: " + q;
            } else if (c == '2') {
                int id{};
                if (!readInt("ID ara: ", id)) continue;
                results.clear();
                auto idx = avlIdIndex_.findIndex(id);
                if (idx.has_value() && *idx < books_.size()) {
                    results.push_back(books_[*idx]);
                }
                header = "AVL ID: " + std::to_string(id);
            } else if (c == '3') {
                const std::string q = readLine("Yazar onek ara: ");
                results = booksFromIds(authorTrie_.searchPrefix(q));
                header = "TRIE YAZAR: " + q;
            } else if (c == '4') {
                const std::string q = readLine("Konu onek ara: ");
                results = booksFromIds(topicTrie_.searchPrefix(q));
                header = "TRIE KONU: " + q;
            } else if (c == '5') {
                int id{};
                if (!readInt("Binary Search ID: ", id)) continue;
                std::vector<Book> sortedById = books_;
                Algorithms::mergeSort(sortedById, 4);
                auto found = Algorithms::binarySearchById(sortedById, id);
                results.clear();
                if (found.has_value()) results.push_back(*found);
                header = "BINSEARCH ID: " + std::to_string(id);
            } else {
                std::cout << "Gecersiz secim.\n";
            }
        }
    }

    bool routeScreen() {
        std::optional<ShelfGraph::RouteResult> lastRoute;

        while (true) {
            shelfGraph_.printGraphMap(lastRoute);

            if (lastRoute) {
                std::cout << "\nSon Rota (" << lastRoute->algorithm << "): ";
                if (!lastRoute->found) {
                    std::cout << "yol bulunamadi.\n";
                } else {
                    for (std::size_t i = 0; i < lastRoute->path.size(); ++i) {
                        std::cout << lastRoute->path[i];
                        if (i + 1 < lastRoute->path.size()) std::cout << " -> ";
                    }
                    std::cout << " | Adim: " << lastRoute->hops
                              << " | Toplam Agirlik: " << lastRoute->totalWeight << "\n";
                }
            }

            std::cout << "\nDugumler: " << shelfGraph_.nodeListText() << "\n"
                      << "Rota: [1] BFS (En Az Adim) | [2] Dijkstra (En Dusuk Agirlik) | [3] Sifirla | [A] Ana Menu | [0] Cikis\n"
                      << "Secim: ";

            std::string cmd = readLine("");
            if (cmd.empty()) continue;

            const char c = static_cast<char>(std::tolower(static_cast<unsigned char>(cmd[0])));
            if (c == 'a') return false;
            if (c == '0') return true;
            if (c == '3') {
                shelfGraph_.resetDefault();
                lastRoute.reset();
                std::cout << ">> Grafik varsayilan hale getirildi.\n";
            } else if (c == '1' || c == '2') {
                const std::string start = readLine("Baslangic dugumu (orn. GIRIS): ");
                const std::string goal = readLine("Hedef dugum (orn. MASA): ");

                if (!shelfGraph_.hasNode(start) || !shelfGraph_.hasNode(goal)) {
                    std::cout << "Gecersiz dugum adi.\n";
                    continue;
                }

                lastRoute = (c == '1')
                    ? shelfGraph_.bfs(start, goal)
                    : shelfGraph_.dijkstra(start, goal);
            } else {
                std::cout << "Gecersiz secim.\n";
            }
        }
    }
};

int main() {
    Library library;

    while (true) {
        std::cout << "\n--- ANA MENU ---\n"
                  << "1. Kitap (Liste / Ekle / Guncelle / Sil / Undo-Redo / AVL / Siralama / CSV-JSON)\n"
                  << "2. Arama (Trie / AVL / BinarySearch)\n"
                  << "3. Raf Rotasi (BFS / Dijkstra)\n"
                  << "0. Cikis (Otomatik CSV + JSON Kaydet)\n"
                  << "Secim: ";

        int choice{};
        if (!(std::cin >> choice)) {
            std::cin.clear();
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            std::cout << "Gecersiz secim.\n";
            continue;
        }
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

        switch (choice) {
            case 1:
                if (library.bookScreen()) {
                    library.saveBothAuto();
                    std::cout << "Cikiliyor...\n";
                    return 0;
                }
                break;
            case 2:
                if (library.searchScreen()) {
                    library.saveBothAuto();
                    std::cout << "Cikiliyor...\n";
                    return 0;
                }
                break;
            case 3:
                if (library.routeScreen()) {
                    library.saveBothAuto();
                    std::cout << "Cikiliyor...\n";
                    return 0;
                }
                break;
            case 0:
                library.saveBothAuto();
                std::cout << "Cikiliyor...\n";
                return 0;
            default:
                std::cout << "Bilinmeyen secim.\n";
                break;
        }
    }
}
