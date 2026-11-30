#include <Geode/Geode.hpp>
#include <Geode/modify/EditorUI.hpp>
#include <Geode/ui/TextInput.hpp>
#include <Geode/utils/web.hpp>
#include <matjson.hpp>
#include <sstream>
#include <set>
#include <cmath>

using namespace geode::prelude;

struct DecoStyle {
    ccColor3B c1 = {140, 40, 220}, c2 = {255, 200, 40}, glow = {190, 80, 255};
    std::string pattern = "gothic", floating = "stars";
};

class DecoGen {
public:
    static void build(const DecoStyle& s, CCArray* sel) {
        auto ui = EditorUI::get();
        auto lvl = LevelEditorLayer::get();
        if (!ui || !lvl || !sel || !sel->count()) return;

        setCol(lvl, 10, s.c1, false);
        setCol(lvl, 11, s.c2, false);
        setCol(lvl, 12, s.glow, true);

        std::set<std::pair<int, int>> grid;
        std::vector<GameObject*> blocks;
        for (auto* obj : CCArrayExt<GameObject*>(sel)) {
            blocks.push_back(obj);
            grid.insert({std::round(obj->getPositionX() / 30.f), std::round(obj->getPositionY() / 30.f)});
        }

        std::stringstream ss;
        for (auto* b : blocks) {
            float x = b->getPositionX(), y = b->getPositionY();
            int gx = std::round(x / 30.f), gy = std::round(y / 30.f);
            bool t = grid.count({gx, gy + 1}), bt = grid.count({gx, gy - 1});
            bool l = grid.count({gx - 1, gy}), r = grid.count({gx + 1, gy});

            add(ss, 211, x, y, 0, 1.f, 10, -2, -5);
            add(ss, s.pattern == "tech" ? 916 : 467, x, y, 0, 0.9f, 11, -1, -2);
            if ((gx + gy) % 2 == 0) add(ss, 1705, x, y, 45, 0.45f, 11, -1, -1);

            if (!t) { add(ss, 503, x, y + 13.f, 0, 1.f, 11, 1, 2); add(ss, 1011, x, y + 12.f, 0, 0.8f, 12, 1, 3); }
            if (!bt) add(ss, 503, x, y - 13.f, 180, 1.f, 11, 1, 2);
            if (!l) add(ss, 503, x - 13.f, y, -90, 1.f, 11, 1, 2);
            if (!r) add(ss, 503, x + 13.f, y, 90, 1.f, 11, 1, 2);
            if (!t && !l) add(ss, 1764, x - 11.f, y + 11.f, 0, 0.6f, 11, 1, 4);
            if (!t && !r) add(ss, 1764, x + 11.f, y + 11.f, 90, 0.6f, 11, 1, 4);

            if (!t && gx % 2 == 0) {
                int fId = s.floating == "chains" ? 468 : (s.floating == "shards" ? 1756 : 1707);
                add(ss, fId, x, y + 26.f, 0, 0.6f, 11, 1, 5);
            }
            if ((gx + gy) % 2 == 0) add(ss, 1011, x, y, 0, 1.8f, 12, 2, 10);
        }

        std::string str = ss.str();
        if (!str.empty()) {
            str.pop_back();
            if (auto objs = ui->createObjectsFromString(str, true, true)) {
                ui->deselectAll();
                ui->selectObjects(objs, true);
                ui->updateButtons();
            }
        }
    }

private:
    static void setCol(LevelEditorLayer* l, int id, ccColor3B c, bool bl) {
        if (!l || !l->m_levelSettings || !l->m_levelSettings->m_effectManager) return;
        if (auto a = l->m_levelSettings->m_effectManager->getColorAction(id)) {
            a->m_fromColor = a->m_toColor = c;
            a->m_blending = bl;
            a->m_fromOpacity = a->m_toOpacity = bl ? 0.65f : 1.f;
        }
    }
    static void add(std::stringstream& ss, int id, float x, float y, int r, float sc, int c, int zl, int zo) {
        ss << "1," << id << ",2," << x << ",3," << y << ",6," << r << ",32," << sc << ",21," << c << ",24," << zl << ",25," << zo << ";";
    }
};

class AIDecoPopup : public geode::Popup<> {
    TextInput* m_input = nullptr;
    CCMenuItemSpriteExtra* m_btn = nullptr;
    EventListener<web::WebTask> m_listener;

    bool setup() override {
        this->setTitle("AI Auto-Decorator");
        auto sz = m_mainLayer->getContentSize();
        m_input = TextInput::create(300.f, "Стиль (напр. JoJo, Tech)...");
        m_input->setPosition({sz.width / 2, sz.height / 2 + 10.f});
        m_mainLayer->addChild(m_input);

        m_btn = CCMenuItemSpriteExtra::create(
            ButtonSprite::create("Создать", "goldFont.fnt", "GJ_button_01.png", 0.8f),
            this, menu_selector(AIDecoPopup::onGen)
        );
        m_btn->setPosition({sz.width / 2, 38.f});
        auto menu = CCMenu::createWithItem(m_btn);
        menu->setPosition({0, 0});
        m_mainLayer->addChild(menu);

        m_listener.bind([this](web::WebTask::Event* e) {
            if (auto res = e->getValue()) {
                m_btn->setEnabled(true);
                if (res->ok()) parseAndBuild(res->string().unwrapOr(""));
            }
        });
        return true;
    }

    void onGen(CCObject*) {
        auto ui = EditorUI::get();
        if (!ui || !ui->getSelectedObjects() || !ui->getSelectedObjects()->count() || m_input->getString().empty()) return;
        m_btn->setEnabled(false);

        std::string p = "GD level deco JSON only for theme '" + m_input->getString() +
            "': {\"c1\":[R,G,B],\"c2\":[R,G,B],\"glow\":[R,G,B],\"pattern\":\"gothic|tech\",\"floating\":\"stars|chains|shards\"}";

        web::WebRequest req;
        req.header("Content-Type", "application/json");
        req.bodyJSON(matjson::makeObject({
            {"messages", matjson::Value::array({matjson::makeObject({{"role", "user"}, {"content", p}})})},
            {"model", "openai"}
        }));
        m_listener.setFilter(req.post("https://pollinations.ai"));
    }

    void parseAndBuild(const std::string& raw) {
        DecoStyle s;
        size_t a = raw.find('{'), b = raw.rfind('}');
        if (a != std::string::npos && b != std::string::npos && b > a) {
            if (auto j = matjson::parse(raw.substr(a, b - a + 1)).ok()) {
                auto parseCol = [&](const char* k, ccColor3B& out) {
                    if (j->contains(k) && (*j)[k].isArray() && (*j)[k].size() == 3)
                        out = {(GLubyte)(*j)[k][0].asInt().unwrapOr(150), (GLubyte)(*j)[k][1].asInt().unwrapOr(50), (GLubyte)(*j)[k][2].asInt().unwrapOr(200)};
                };
                parseCol("c1", s.c1); parseCol("c2", s.c2); parseCol("glow", s.glow);
                if (j->contains("pattern")) s.pattern = (*j)["pattern"].asString().unwrapOr("gothic");
                if (j->contains("floating")) s.floating = (*j)["floating"].asString().unwrapOr("stars");
            }
        }
        if (auto ui = EditorUI::get()) DecoGen::build(s, ui->getSelectedObjects());
        this->onClose(nullptr);
    }

public:
    static AIDecoPopup* create() {
        auto r = new AIDecoPopup();
        if (r && r->initAnchored(340.f, 160.f)) { r->autorelease(); return r; }
        CC_SAFE_DELETE(r);
        return nullptr;
    }
};

class SpiderBtn : public CCLayer {
    CCSprite* m_spr = nullptr;
    bool m_drag = false;
    CCPoint m_tStart, m_nStart;

    bool init() override {
        if (!CCLayer::init()) return false;
        m_spr = CCSprite::createWithSpriteFrameName("spider_01_001.png");
        if (!m_spr) m_spr = CCSprite::createWithSpriteFrameName("GJ_plusBtn_001.png");
        m_spr->setScale(0.9f);
        this->setContentSize(m_spr->getScaledContentSize());
        m_spr->setPosition(this->getContentSize() / 2);
        this->addChild(m_spr);
        this->setTouchEnabled(true);
        this->setTouchMode(kCCTouchesOneByOne);
        this->setTouchPriority(-500);
        this->setPosition({Mod::get()->getSavedValue<float>("bx", 100.f), Mod::get()->getSavedValue<float>("by", 200.f)});
        return true;
    }

    bool ccTouchBegan(CCTouch* t, CCEvent*) override {
        auto p = this->getParent()->convertToNodeSpace(t->getLocation());
        if (!this->boundingBox().containsPoint(p)) return false;
        m_tStart = p; m_nStart = this->getPosition(); m_drag = false;
        return true;
    }

    void ccTouchMoved(CCTouch* t, CCEvent*) override {
        auto d = this->getParent()->convertToNodeSpace(t->getLocation()) - m_tStart;
        if (ccpLength(d) > 5.f) m_drag = true;
        if (m_drag) this->setPosition(m_nStart + d);
    }

    void ccTouchEnded(CCTouch*, CCEvent*) override {
        if (m_drag) {
            Mod::get()->setSavedValue("bx", this->getPositionX());
            Mod::get()->setSavedValue("by", this->getPositionY());
        } else AIDecoPopup::create()->show();
    }

public:
    static SpiderBtn* create() {
        auto r = new SpiderBtn();
        if (r && r->init()) { r->autorelease(); return r; }
        CC_SAFE_DELETE(r);
        return nullptr;
    }
};

class $modify(EditorUI) {
    bool init(LevelEditorLayer* l) {
        if (!EditorUI::init(l)) return false;
        auto b = SpiderBtn::create();
        b->setZOrder(100);
        this->addChild(b);
        return true;
    }
};
