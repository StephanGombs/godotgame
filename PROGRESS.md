# Rhythm Game — Project Progress

## Phase 1: Backend Foundation
- [x] Set up FastAPI project structure (all folders + `__init__.py` files)
- [x] Create `config.py` with Pydantic settings and `.env` file
- [x] Create `database.py` with async engine and connection pooling
- [x] Define SQLAlchemy ORM models: `User`, `Score`, `Purchase`
- [x] Configure Alembic (`alembic.ini` + async `env.py`)
- [x] Create Pydantic v2 schemas for all domains
- [ ] Install dependencies (`pip install -r requirements.txt`)
- [ ] Set up local PostgreSQL database + update `.env` DATABASE_URL
- [ ] Run initial migration (`alembic revision --autogenerate -m "init"`)
- [ ] Apply migration (`alembic upgrade head`)

## Phase 2: Core Services
- [x] `UserService`: register, login, get_user, update_funds, update_shields
- [x] `ScoreService`: submit_score (atomic), get_leaderboard, get_user_best_score, get_user_score_history
- [x] `ShopService`: purchase_shields (atomic), get_shop_items, get_purchase_history
- [x] `security.py`: bcrypt password hashing + JWT token helpers
- [x] `exceptions.py`: custom exception types
- [ ] Write unit tests for each service (real DB, no mocks)

## Phase 3: API Endpoints
- [x] `POST /users/register` — create account
- [x] `POST /users/login` — authenticate
- [x] `GET /users/{user_id}` — get profile
- [x] `GET /users/{user_id}/best-score` — personal best
- [x] `POST /scores` — submit score + update funds atomically
- [x] `GET /leaderboard` — top N scores with usernames
- [x] `GET /shop/items` — list shop items
- [x] `POST /shop/purchase` — buy shields
- [x] Exception handlers wired in `main.py`
- [x] CORS middleware configured
- [ ] Manual endpoint testing (Postman / curl)

## Phase 4: Godot Core Gameplay
- [x] `game_manager.gd` — score/funds/shields tracking, timing windows
- [x] `note.gd` — note movement, direction colors, group registration
- [x] `note_spawner.gd` — timed note spawning from screen edges
- [x] `hit_detector.gd` — input handling and proximity-based hit detection
- [x] `game.gd` — game scene root: HUD updates, pause toggle, game-over handler
- [x] `circle_visual.gd` — draws center circle with 4 colored sections
- [x] `game.tscn` — game scene with circle, spawner, detector, HUD, pause menu
- [x] `note.tscn` — Area2D + ColorRect + CollisionShape2D
- [x] Autoloads wired in `project.godot` (GameManager, UserSession, ApiClient)
- [x] Input actions registered (move_up/down/left/right = WASD)
- [ ] Test local gameplay loop (open project in Godot editor)

## Phase 5: Integration
- [x] `api_client.gd` — HTTPRequest wrapper for all backend endpoints
- [x] `user_session.gd` — global session singleton
- [x] `main_menu.tscn` — login/register form + navigation buttons
- [x] Login/register buttons connected to `ApiClient`
- [x] End-of-game submits score via `ApiClient.submit_score()`
- [x] Leaderboard scene fetches from `GET /leaderboard`
- [ ] Full loop test: login → play → submit score → view leaderboard

## Phase 6: Shop & Shields
- [x] `shop.gd` — UI logic for viewing funds/shields and buying
- [x] `shop.tscn` — shop scene with quantity input and buy button
- [x] Shield purchase wired to `ApiClient.purchase_shields()`
- [x] Shield consumption in gameplay (miss uses shield or triggers game-over)
- [ ] Test economy loop: earn funds → buy shields → use in game

## Phase 7: Menus & Polish
- [x] `main_menu.tscn` — login, register, nav buttons
- [x] `game.tscn` — gameplay with HUD (score/funds/shields/timing feedback)
- [x] `leaderboard.tscn` — scrollable top-score list
- [x] `shop.tscn` — funds display and purchase flow
- [x] `pause_menu.tscn` — resume/restart/main-menu/quit (Escape to toggle)
- [x] `quit_dialog.tscn` — confirm before exiting

---

## To Run the Game

### Backend Setup (one-time)
```bash
cd backend
pip install -r requirements.txt
# Edit .env: set DATABASE_URL to your PostgreSQL instance
alembic revision --autogenerate -m "init"
alembic upgrade head
uvicorn app.main:app --reload
```

### Godot
Open `rhythm/` folder as a Godot 4.5 project. Press F5 to run.

Controls: Arrow keys or WASD | Escape = pause

---

## Bugs / Known Issues
_None logged yet._

## Notes
- All backend business logic is complete and awaits a live PostgreSQL connection.
- All Godot scenes and scripts are wired; open in Godot editor to test.
- Update `DATABASE_URL` in `backend/.env` before running the server.
