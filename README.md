https://www.testingjavascript.com/

eslint-config-prettier disables any rules that prettier renders useless

Commands npx eslint . --fix npx prettier src/example.js npx prettier
src/example.js --write npx tsc Sometimes we don't want the tsc to compile our
code, we might prefer that babel does that, and limit tsc to do typechecking In
order to not compile with tsc, we add to the tsconfig.json

{ "compilerOptions": { "noEmit": true, "baseUrl": "./src" } }

By default babel is not capable of parsing TS we also need eslint to be able to
parse TS files

-- tells npm to forward de remaining arguments to the script on the left

With the flag --no-verify we can skip husky pre-commit validations

Ojo, no sé por qué instalando husky con pnpm, no me ha creado los git hooks. Lo
he tenido que instalar con npm

Lintstaged is used for this: Rather than failing when a developer has failed to
format their files or run linting on all the files in the project on every
commit, it would be even better to just automatically format the files on commit
and only check the relevant files with eslint. Let’s use lint-staged to run
scripts on the files that are going to be committed as part of our precommit
hook with husky
